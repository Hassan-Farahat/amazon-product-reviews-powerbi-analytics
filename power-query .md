# Power Query (M) ETL Documentation

This document details the Power Query transformations used to clean `Portfolio - Amazon.csv` and build the star-schema data model (`Fact Review`, `Dim Product`, and `Dim User`).

---

## 1. `Fact Review` (Fact Table)

* **Grain:** One row per individual product review (`Review ID`).
* **Purpose:** Stores numerical measures (`Discounted Price`, `Actual Price`, `Discount Percentage`, `Rating`, `Rating Count`) linked to `Product ID` and `User ID`.
* **Key Transformations:**
  * Removed rating errors and stripped `₹` currency symbols before casting prices and ratings to numeric/currency types.
  * Validated list alignment across `Review Id`, `User Id`, and `User Name` per row (filtering out 12 rows with mismatched counts to prevent corrupted pairings).
  * Zipped `Review Id`, `User Id`, and `User Name` via `List.Zip` before expanding rows—preventing Cartesian cross-join multiplication—and deduplicated on `Review ID`.

```powerquery
let
    Source = Csv.Document(File.Contents("C:\Users\Hassa\Downloads\Portfolio - Amazon.csv"),[Delimiter=",", Columns=16, Encoding=65001, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"product_id", type text}, {"product_name", type text}, {"category", type text}, {"discounted_price", type text}, {"actual_price", type text}, {"discount_percentage", Percentage.Type}, {"rating", type number}, {"rating_count", Int64.Type}, {"about_product", type text}, {"user_id", type text}, {"user_name", type text}, {"review_id", type text}, {"review_title", type text}, {"review_content", type text}, {"img_link", type text}, {"product_link", type text}}),
    #"Headers" = Table.TransformColumnNames(#"Changed Type",Text.Proper),
    #"Headers1" = Table.TransformColumnNames(#"Headers",each Text.Replace(_,"_"," ")),
    #"Removed Errors" = Table.RemoveRowsWithErrors(Headers1, {"Rating"}),
    #"Removed Columns" = Table.RemoveColumns(#"Removed Errors",{"Product Link", "Img Link", "Review Content", "Review Title"}),
    #"Changed Type2" = Table.TransformColumnTypes(#"Removed Columns",{{"User Name", type text}}),
    #"Replaced Value" = Table.ReplaceValue(#"Changed Type2","Placeholder","N/A",Replacer.ReplaceText,{"User Name"}),
    #"Replaced Value1" = Table.ReplaceValue(#"Replaced Value","","N/A",Replacer.ReplaceValue,{"User Name"}),
    #"Changed Type3" = Table.TransformColumnTypes(#"Replaced Value1",{{"User Id", type text}}),
    #"Removed Columns1" = Table.RemoveColumns(#"Changed Type3",{"About Product"}),
    #"Replaced Value2" = Table.ReplaceValue(#"Removed Columns1","₹","",Replacer.ReplaceText,{"Actual Price"}),
    #"Changed Type1" = Table.TransformColumnTypes(#"Replaced Value2",{{"Actual Price", Currency.Type}}),
    #"Replaced Value3" = Table.ReplaceValue(#"Changed Type1","₹","",Replacer.ReplaceText,{"Discounted Price"}),
    #"Changed Type4" = Table.TransformColumnTypes(#"Replaced Value3",{{"Discounted Price", Currency.Type}}),
    #"Split Column by Delimiter2" = Table.SplitColumn(#"Changed Type4", "Category", Splitter.SplitTextByDelimiter("|", QuoteStyle.Csv), {"Category.1", "Category.2", "Category.3", "Category.4", "Category.5"}),
    #"Changed Type5" = Table.TransformColumnTypes(#"Split Column by Delimiter2",{{"Category.1", type text}, {"Category.2", type text}, {"Category.3", type text}, {"Category.4", type text}, {"Category.5", type text}}),
    #"Removed Columns2" = Table.RemoveColumns(#"Changed Type5",{"Category.3", "Category.4", "Category.5"}),
    #"Renamed Columns" = Table.RenameColumns(#"Removed Columns2",{{"Category.1", "Category"}, {"Category.2", "Sub Category"}}),
    #"Trimmed Text" = Table.TransformColumns(#"Renamed Columns",{{"Product Name", Text.Trim, type text}}),
    #"Cleaned Text" = Table.TransformColumns(#"Trimmed Text",{{"Product Name", Text.Clean, type text}}),
    #"Replaced Value4" = Table.ReplaceValue(#"Cleaned Text","  "," ",Replacer.ReplaceText,{"Product Name"}),
    #"Replaced Value5" = Table.ReplaceValue(#"Replaced Value4","  "," ",Replacer.ReplaceText,{"Product Name"}),
    #"Replaced Value6" = Table.ReplaceValue(#"Replaced Value5","  "," ",Replacer.ReplaceText,{"Product Name"}),
    #"Inserted Text Before Delimiter" = Table.AddColumn(#"Replaced Value6", "Text Before Delimiter", each Text.BeforeDelimiter([Product Name], " "), type text),
    #"Reordered Columns" = Table.ReorderColumns(#"Inserted Text Before Delimiter",{"Product Id", "Product Name", "Text Before Delimiter", "Category", "Sub Category", "Discounted Price", "Actual Price", "Discount Percentage", "Rating", "Rating Count", "User Id", "User Name"}),
    #"Replaced Value7" = Table.ReplaceValue(#"Reordered Columns","™","",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value8" = Table.ReplaceValue(#"Replaced Value7","®","",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value9" = Table.ReplaceValue(#"Replaced Value8",",","",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value10" = Table.ReplaceValue(#"Replaced Value9","iPhone","Apple",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value11" = Table.ReplaceValue(#"Replaced Value10","3M","Unknown",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value12" = Table.ReplaceValue(#"Replaced Value11","4","Unknown",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value13" = Table.ReplaceValue(#"Replaced Value12","10k","Unknown",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value14" = Table.ReplaceValue(#"Replaced Value13","!!HANEUL!!1000","Unknown",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value15" = Table.ReplaceValue(#"Replaced Value14","10WeRun","WeRun",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value16" = Table.ReplaceValue(#"Replaced Value15","!!1000","Unknown",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Renamed Columns1" = Table.RenameColumns(#"Replaced Value16",{{"Text Before Delimiter", "Brand"}}),
    #"Removed Columns3" = Table.RemoveColumns(#"Renamed Columns1",{"Product Name", "Brand", "Category", "Sub Category"}),
    #"Added Custom2" = Table.AddColumn(#"Removed Columns3", "Custom", each List.Count(Text.Split([Review Id], ",")) = List.Count(Text.Split([User Id], ",")) and List.Count(Text.Split([User Id], ",")) = List.Count(Text.Split([User Name], ","))),
    #"Filtered Rows" = Table.SelectRows(#"Added Custom2", each ([Custom] = true)),
    #"Added Custom" = Table.AddColumn(#"Filtered Rows", "ZippedList", each List.Zip({Text.Split([Review Id],","),Text.Split([User Id],","),Text.Split([User Name],",")})),
    #"Removed Columns6" = Table.RemoveColumns(#"Added Custom",{"Custom"}),
    #"Removed Columns4" = Table.RemoveColumns(#"Removed Columns6",{"User Id", "Review Id", "User Name"}),
    #"Expanded ZippedList" = Table.ExpandListColumn(#"Removed Columns4", "ZippedList"),
    #"Added Custom1" = Table.AddColumn(#"Expanded ZippedList", "ZippedRecord", each Record.FromList([ZippedList],{"Review ID","User ID","User Name"})),
    #"Removed Columns5" = Table.RemoveColumns(#"Added Custom1",{"ZippedList"}),
    #"Expanded ZippedRecord" = Table.ExpandRecordColumn(#"Removed Columns5", "ZippedRecord", {"Review ID", "User ID", "User Name"}, {"Review ID", "User ID", "User Name"}),
    #"Removed Duplicates" = Table.Distinct(#"Expanded ZippedRecord", {"Review ID"}),
    #"Renamed Columns2" = Table.RenameColumns(#"Removed Duplicates",{{"Product Id", "Product ID"}}),
    #"Changed Type6" = Table.TransformColumnTypes(#"Renamed Columns2",{{"Review ID", type text}, {"User ID", type text}, {"User Name", type text}}),
    #"Removed Columns7" = Table.RemoveColumns(#"Changed Type6",{"User Name"}),
    #"Reordered Columns1" = Table.ReorderColumns(#"Removed Columns7",{"Product ID", "Discounted Price", "Actual Price", "Discount Percentage", "Rating", "Rating Count", "User ID", "Review ID"})
in
    #"Reordered Columns1"
```

---

## 2. `Dim Product` (Dimension Table)

* **Grain:** One row per unique product (`Product Id`).
* **Purpose:** Provides descriptive product attributes (`Product Name`, `Brand`, `Category`, `Sub Category`) for slicing and filtering.
* **Key Transformations:**
  * Split pipe-delimited `Category` strings into top-level `Category` and `Sub Category`.
  * Trimmed/cleaned extra whitespace from `Product Name` and extracted the leading token as `Brand`.
  * Stripped trademark/punctuation symbols (`™`, `®`, `,`) and standardized brand variants and non-brand tokens into clean names or `Unknown`, then deduplicated on `Product Id`.

```powerquery
let
    Source = Csv.Document(File.Contents("C:\Users\Hassa\Downloads\Portfolio - Amazon.csv"),[Delimiter=",", Columns=16, Encoding=65001, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"product_id", type text}, {"product_name", type text}, {"category", type text}, {"discounted_price", type text}, {"actual_price", type text}, {"discount_percentage", Percentage.Type}, {"rating", type number}, {"rating_count", Int64.Type}, {"about_product", type text}, {"user_id", type text}, {"user_name", type text}, {"review_id", type text}, {"review_title", type text}, {"review_content", type text}, {"img_link", type text}, {"product_link", type text}}),
    #"Headers" = Table.TransformColumnNames(#"Changed Type",Text.Proper),
    #"Headers1" = Table.TransformColumnNames(#"Headers",each Text.Replace(_,"_"," ")),
    #"Removed Errors" = Table.RemoveRowsWithErrors(Headers1, {"Rating"}),
    #"Removed Columns" = Table.RemoveColumns(#"Removed Errors",{"Product Link", "Img Link", "Review Content", "Review Title"}),
    #"Changed Type2" = Table.TransformColumnTypes(#"Removed Columns",{{"User Name", type text}}),
    #"Replaced Value" = Table.ReplaceValue(#"Changed Type2","Placeholder","N/A",Replacer.ReplaceText,{"User Name"}),
    #"Replaced Value1" = Table.ReplaceValue(#"Replaced Value","","N/A",Replacer.ReplaceValue,{"User Name"}),
    #"Changed Type3" = Table.TransformColumnTypes(#"Replaced Value1",{{"User Id", type text}}),
    #"Removed Columns1" = Table.RemoveColumns(#"Changed Type3",{"About Product"}),
    #"Replaced Value2" = Table.ReplaceValue(#"Removed Columns1","₹","",Replacer.ReplaceText,{"Actual Price"}),
    #"Changed Type1" = Table.TransformColumnTypes(#"Replaced Value2",{{"Actual Price", Currency.Type}}),
    #"Replaced Value3" = Table.ReplaceValue(#"Changed Type1","₹","",Replacer.ReplaceText,{"Discounted Price"}),
    #"Changed Type4" = Table.TransformColumnTypes(#"Replaced Value3",{{"Discounted Price", Currency.Type}}),
    #"Split Column by Delimiter2" = Table.SplitColumn(#"Changed Type4", "Category", Splitter.SplitTextByDelimiter("|", QuoteStyle.Csv), {"Category.1", "Category.2", "Category.3", "Category.4", "Category.5"}),
    #"Changed Type5" = Table.TransformColumnTypes(#"Split Column by Delimiter2",{{"Category.1", type text}, {"Category.2", type text}, {"Category.3", type text}, {"Category.4", type text}, {"Category.5", type text}}),
    #"Removed Columns2" = Table.RemoveColumns(#"Changed Type5",{"Category.3", "Category.4", "Category.5"}),
    #"Renamed Columns" = Table.RenameColumns(#"Removed Columns2",{{"Category.1", "Category"}, {"Category.2", "Sub Category"}}),
    #"Trimmed Text" = Table.TransformColumns(#"Renamed Columns",{{"Product Name", Text.Trim, type text}}),
    #"Cleaned Text" = Table.TransformColumns(#"Trimmed Text",{{"Product Name", Text.Clean, type text}}),
    #"Replaced Value4" = Table.ReplaceValue(#"Cleaned Text","  "," ",Replacer.ReplaceText,{"Product Name"}),
    #"Replaced Value5" = Table.ReplaceValue(#"Replaced Value4","  "," ",Replacer.ReplaceText,{"Product Name"}),
    #"Replaced Value6" = Table.ReplaceValue(#"Replaced Value5","  "," ",Replacer.ReplaceText,{"Product Name"}),
    #"Inserted Text Before Delimiter" = Table.AddColumn(#"Replaced Value6", "Text Before Delimiter", each Text.BeforeDelimiter([Product Name], " "), type text),
    #"Reordered Columns" = Table.ReorderColumns(#"Inserted Text Before Delimiter",{"Product Id", "Product Name", "Text Before Delimiter", "Category", "Sub Category", "Discounted Price", "Actual Price", "Discount Percentage", "Rating", "Rating Count", "User Id", "User Name"}),
    #"Replaced Value7" = Table.ReplaceValue(#"Reordered Columns","™","",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value8" = Table.ReplaceValue(#"Replaced Value7","®","",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value9" = Table.ReplaceValue(#"Replaced Value8",",","",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value10" = Table.ReplaceValue(#"Replaced Value9","iPhone","Apple",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value11" = Table.ReplaceValue(#"Replaced Value10","3M","Unknown",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value12" = Table.ReplaceValue(#"Replaced Value11","4","Unknown",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value13" = Table.ReplaceValue(#"Replaced Value12","10k","Unknown",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value14" = Table.ReplaceValue(#"Replaced Value13","!!HANEUL!!1000","Unknown",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value15" = Table.ReplaceValue(#"Replaced Value14","10WeRun","WeRun",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value16" = Table.ReplaceValue(#"Replaced Value15","!!1000","Unknown",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Renamed Columns1" = Table.RenameColumns(#"Replaced Value16",{{"Text Before Delimiter", "Brand"}}),
    #"Removed Other Columns" = Table.SelectColumns(#"Renamed Columns1",{"Product Id", "Product Name", "Brand", "Category", "Sub Category"}),
    #"Removed Duplicates" = Table.Distinct(#"Removed Other Columns", {"Product Id"}),
    #"Replaced Value17" = Table.ReplaceValue(#"Removed Duplicates","SoniVision","Soni",Replacer.ReplaceValue,{"Brand"}),
    #"Replaced Value18" = Table.ReplaceValue(#"Replaced Value17","realme","Realme",Replacer.ReplaceValue,{"Brand"}),
    #"Replaced Value19" = Table.ReplaceValue(#"Replaced Value18","USB","Oraimo",Replacer.ReplaceValue,{"Brand"}),
    #"Replaced Value20" = Table.ReplaceValue(#"Replaced Value19","Amozo","Unknown",Replacer.ReplaceValue,{"Brand"}),
    #"Replaced Value21" = Table.ReplaceValue(#"Replaced Value20","Noise_Colorfit","Unknown",Replacer.ReplaceValue,{"Brand"}),
    #"Replaced Value22" = Table.ReplaceValue(#"Replaced Value21","Brand","Unknown",Replacer.ReplaceValue,{"Brand"}),
    #"Replaced Value23" = Table.ReplaceValue(#"Replaced Value22","TABLE","Unknown",Replacer.ReplaceValue,{"Brand"}),
    #"Replaced Value24" = Table.ReplaceValue(#"Replaced Value23","R","Unknown",Replacer.ReplaceValue,{"Brand"}),
    #"Replaced Value25" = Table.ReplaceValue(#"Replaced Value24","Dr","Unknown",Replacer.ReplaceValue,{"Brand"}),
    #"Replaced Value26" = Table.ReplaceValue(#"Replaced Value25","Tom","Unknown",Replacer.ReplaceValue,{"Brand"}),
    #"Replaced Value27" = Table.ReplaceValue(#"Replaced Value26","Multifunctional","Unknown",Replacer.ReplaceValue,{"Brand"}),
    #"Replaced Value28" = Table.ReplaceValue(#"Replaced Value27","MUnknown.","Unknown",Replacer.ReplaceValue,{"Brand"}),
    #"Replaced Value29" = Table.ReplaceValue(#"Replaced Value28","Unknownacold","Unknown",Replacer.ReplaceValue,{"Brand"}),
    #"Replaced Value30" = Table.ReplaceValue(#"Replaced Value29","T","Unknown",Replacer.ReplaceValue,{"Brand"}),
    #"Replaced Value31" = Table.ReplaceValue(#"Replaced Value30","Empty","Unknown",Replacer.ReplaceValue,{"Brand"}),
    #"Replaced Value32" = Table.ReplaceValue(#"Replaced Value31","Cafe","Unknown",Replacer.ReplaceValue,{"Brand"}),
    #"Replaced Value33" = Table.ReplaceValue(#"Replaced Value32","SUJAUnknownA","Unknown",Replacer.ReplaceValue,{"Brand"}),
    #"Replaced Value34" = Table.ReplaceValue(#"Replaced Value33","CAUnknownDEX","CARDEX",Replacer.ReplaceValue,{"Brand"}),
    #"Replaced Value35" = Table.ReplaceValue(#"Replaced Value34","Eco","Unknown",Replacer.ReplaceValue,{"Brand"}),
    #"Replaced Value36" = Table.ReplaceValue(#"Replaced Value35","Monitor","Unknown",Replacer.ReplaceValue,{"Brand"}),
    #"Replaced Value37" = Table.ReplaceValue(#"Replaced Value36","Aqua","Unknown",Replacer.ReplaceValue,{"Brand"}),
    #"Replaced Value38" = Table.ReplaceValue(#"Replaced Value37","Model-PUnknown","Unknown",Replacer.ReplaceValue,{"Brand"})
in
    #"Replaced Value38"
```

---

## 3. `Dim User` (Dimension Table)

* **Grain:** One row per unique reviewer (`User ID`).
* **Purpose:** Stores deduplicated customer profiles (`User ID`, `User Name`) linked to `Fact Review`.
* **Key Transformations:**
  * Standardized missing or placeholder reviewer names to `N/A`.
  * Applied the same `List.Zip` alignment check and position-by-position expansion used in `Fact Review`.
  * Selected `User ID` and `User Name` and removed duplicate `User ID` records.

```powerquery
let
    Source = Csv.Document(File.Contents("C:\Users\Hassa\Downloads\Portfolio - Amazon.csv"),[Delimiter=",", Columns=16, Encoding=65001, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"product_id", type text}, {"product_name", type text}, {"category", type text}, {"discounted_price", type text}, {"actual_price", type text}, {"discount_percentage", Percentage.Type}, {"rating", type number}, {"rating_count", Int64.Type}, {"about_product", type text}, {"user_id", type text}, {"user_name", type text}, {"review_id", type text}, {"review_title", type text}, {"review_content", type text}, {"img_link", type text}, {"product_link", type text}}),
    #"Headers" = Table.TransformColumnNames(#"Changed Type",Text.Proper),
    #"Headers1" = Table.TransformColumnNames(#"Headers",each Text.Replace(_,"_"," ")),
    #"Removed Errors" = Table.RemoveRowsWithErrors(Headers1, {"Rating"}),
    #"Removed Columns" = Table.RemoveColumns(#"Removed Errors",{"Product Link", "Img Link", "Review Content", "Review Title"}),
    #"Changed Type2" = Table.TransformColumnTypes(#"Removed Columns",{{"User Name", type text}}),
    #"Replaced Value" = Table.ReplaceValue(#"Changed Type2","Placeholder","N/A",Replacer.ReplaceText,{"User Name"}),
    #"Replaced Value1" = Table.ReplaceValue(#"Replaced Value","","N/A",Replacer.ReplaceValue,{"User Name"}),
    #"Changed Type3" = Table.TransformColumnTypes(#"Replaced Value1",{{"User Id", type text}}),
    #"Removed Columns1" = Table.RemoveColumns(#"Changed Type3",{"About Product"}),
    #"Replaced Value2" = Table.ReplaceValue(#"Removed Columns1","₹","",Replacer.ReplaceText,{"Actual Price"}),
    #"Changed Type1" = Table.TransformColumnTypes(#"Replaced Value2",{{"Actual Price", Currency.Type}}),
    #"Replaced Value3" = Table.ReplaceValue(#"Changed Type1","₹","",Replacer.ReplaceText,{"Discounted Price"}),
    #"Changed Type4" = Table.TransformColumnTypes(#"Replaced Value3",{{"Discounted Price", Currency.Type}}),
    #"Split Column by Delimiter2" = Table.SplitColumn(#"Changed Type4", "Category", Splitter.SplitTextByDelimiter("|", QuoteStyle.Csv), {"Category.1", "Category.2", "Category.3", "Category.4", "Category.5"}),
    #"Changed Type5" = Table.TransformColumnTypes(#"Split Column by Delimiter2",{{"Category.1", type text}, {"Category.2", type text}, {"Category.3", type text}, {"Category.4", type text}, {"Category.5", type text}}),
    #"Removed Columns2" = Table.RemoveColumns(#"Changed Type5",{"Category.3", "Category.4", "Category.5"}),
    #"Renamed Columns" = Table.RenameColumns(#"Removed Columns2",{{"Category.1", "Category"}, {"Category.2", "Sub Category"}}),
    #"Trimmed Text" = Table.TransformColumns(#"Renamed Columns",{{"Product Name", Text.Trim, type text}}),
    #"Cleaned Text" = Table.TransformColumns(#"Trimmed Text",{{"Product Name", Text.Clean, type text}}),
    #"Replaced Value4" = Table.ReplaceValue(#"Cleaned Text","  "," ",Replacer.ReplaceText,{"Product Name"}),
    #"Replaced Value5" = Table.ReplaceValue(#"Replaced Value4","  "," ",Replacer.ReplaceText,{"Product Name"}),
    #"Replaced Value6" = Table.ReplaceValue(#"Replaced Value5","  "," ",Replacer.ReplaceText,{"Product Name"}),
    #"Inserted Text Before Delimiter" = Table.AddColumn(#"Replaced Value6", "Text Before Delimiter", each Text.BeforeDelimiter([Product Name], " "), type text),
    #"Reordered Columns" = Table.ReorderColumns(#"Inserted Text Before Delimiter",{"Product Id", "Product Name", "Text Before Delimiter", "Category", "Sub Category", "Discounted Price", "Actual Price", "Discount Percentage", "Rating", "Rating Count", "User Id", "User Name"}),
    #"Replaced Value7" = Table.ReplaceValue(#"Reordered Columns","™","",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value8" = Table.ReplaceValue(#"Replaced Value7","®","",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value9" = Table.ReplaceValue(#"Replaced Value8",",","",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value10" = Table.ReplaceValue(#"Replaced Value9","iPhone","Apple",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value11" = Table.ReplaceValue(#"Replaced Value10","3M","Unknown",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value12" = Table.ReplaceValue(#"Replaced Value11","4","Unknown",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value13" = Table.ReplaceValue(#"Replaced Value12","10k","Unknown",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value14" = Table.ReplaceValue(#"Replaced Value13","!!HANEUL!!1000","Unknown",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value15" = Table.ReplaceValue(#"Replaced Value14","10WeRun","WeRun",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Replaced Value16" = Table.ReplaceValue(#"Replaced Value15","!!1000","Unknown",Replacer.ReplaceText,{"Text Before Delimiter"}),
    #"Renamed Columns1" = Table.RenameColumns(#"Replaced Value16",{{"Text Before Delimiter", "Brand"}}),
    #"Removed Columns3" = Table.RemoveColumns(#"Renamed Columns1",{"Product Name", "Brand", "Category", "Sub Category"}),
    #"Added Custom2" = Table.AddColumn(#"Removed Columns3", "Custom", each List.Count(Text.Split([Review Id], ",")) = List.Count(Text.Split([User Id], ",")) and List.Count(Text.Split([User Id], ",")) = List.Count(Text.Split([User Name], ","))),
    #"Filtered Rows" = Table.SelectRows(#"Added Custom2", each ([Custom] = true)),
    #"Added Custom" = Table.AddColumn(#"Filtered Rows", "ZippedList", each List.Zip({Text.Split([Review Id],","),Text.Split([User Id],","),Text.Split([User Name],",")})),
    #"Removed Columns6" = Table.RemoveColumns(#"Added Custom",{"Custom"}),
    #"Removed Columns4" = Table.RemoveColumns(#"Removed Columns6",{"User Id", "Review Id", "User Name"}),
    #"Expanded ZippedList" = Table.ExpandListColumn(#"Removed Columns4", "ZippedList"),
    #"Added Custom1" = Table.AddColumn(#"Expanded ZippedList", "ZippedRecord", each Record.FromList([ZippedList],{"Review ID","User ID","User Name"})),
    #"Removed Columns5" = Table.RemoveColumns(#"Added Custom1",{"ZippedList"}),
    #"Expanded ZippedRecord" = Table.ExpandRecordColumn(#"Removed Columns5", "ZippedRecord", {"Review ID", "User ID", "User Name"}, {"Review ID", "User ID", "User Name"}),
    #"Removed Duplicates" = Table.Distinct(#"Expanded ZippedRecord", {"Review ID"}),
    #"Renamed Columns2" = Table.RenameColumns(#"Removed Duplicates",{{"Product Id", "Product ID"}}),
    #"Changed Type6" = Table.TransformColumnTypes(#"Renamed Columns2",{{"Review ID", type text}, {"User ID", type text}, {"User Name", type text}}),
    #"Removed Other Columns" = Table.SelectColumns(#"Changed Type6",{"User Name", "User ID"}),
    #"Removed Duplicates1" = Table.Distinct(#"Removed Other Columns", {"User ID"}),
    #"Reordered Columns1" = Table.ReorderColumns(#"Removed Duplicates1",{"User ID", "User Name"})
in
    #"Reordered Columns1"
```