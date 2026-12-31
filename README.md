# Super Store Sales Dashboard

I wanted a simple view of Super Store sales for 2019 and 2020: where sales and profit were coming from, and a short forecast I could put on a second page. This repo is the Power BI file plus a PDF export of the report.

## Data

I loaded `SuperStore_Sales_Dataset.csv`. After the Power Query steps the table has 5,901 rows. Orders run from 1 Jan 2019 to 31 Dec 2020, all in the United States. There are 3,003 order IDs and 773 customers.

The CSV is not in this repo. The model still points at `C:\Users\ADMIN\Downloads\SuperStore_Sales_Dataset.csv` from when I built the file. I did not find a license or source note saved with the project, so I am leaving that blank.

In Power Query I dropped `ind1` and `ind2` (both empty) and replaced `#N/A` in Returns with 0. I also added `AvergDelivery`, which is the day gap between Order Date and Ship Date.

## Dashboard

Page 1 is the sales dashboard. Region slicer at the top. Cards for Sales, Orders, and Profit. Donuts for payment mode, segment, and state. Bars for ship mode, category, and sub-category. Two area charts for monthly sales and monthly profit, with year on the legend so 2019 and 2020 sit together.

The Orders card is summing Quantity. The label still says Orders.

Page 2 is a 15-day forecast with a 95% band. The line is daily `AvergDelivery`. There is another forecast page in the file, named DulipicateForecasting, that uses Sales instead. The PDF export is the dashboard plus the AvergDelivery forecast page.

When I exported the PDF, Region was set to West. That is why the cards show 7,298, 522K, and 68K.

## What I saw in the numbers

Across the full file, sales are $1,565,804 and profit is $175,262.

2019 sales were $564,680. 2020 sales were $1,001,125. Profit went from $81,823 to $93,439, so the jump in sales did not show up the same way in profit.

West is the largest region ($522,441 sales, $67,860 profit). South is the smallest on sales ($252,121).

Office Supplies leads category sales at $643,708. Technology is next at $470,588, and it makes more profit ($90,458 vs $74,797). Furniture sells $451,509 and keeps about $10,007. Tables are the sore spot: $119,294 sales and -$11,092 profit.

COD is about 43% of sales, Online about 35%, Cards about 22%. Consumer is the biggest segment.

Standard Class carries most of the shipping sales. Same Day is a small share. Average order-to-ship time is 3.93 days.

Returns are flagged on 287 rows. I never put returns on the dashboard.

## Opening it

Open `Super Store Sales Dasboard.pbix` in Power BI Desktop. The filename is missing the h in Dashboard. I left the name as it was uploaded.

Refresh will fail unless you change the CSV path. The data is already in the model, so the pages still open without a refresh.

If you only want to look, use `Super Store Sales Dashboard_PowerBI.pdf`.

## Next / limitations

I would rename the Orders card, or switch it to a distinct count of Order ID.

I would put the Sales forecast on the page I actually export. Right now the exported forecast is delivery days.

I would add returns, and I would keep the CSV with the project so someone else can refresh it.

This file has no discount column, so I cannot tell from here why Tables lose money.
