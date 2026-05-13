# W01 Assignment Notes

## Part 1 - Additional Pizza Record

HTTP/1.1 200 OK

[
  {
    "id": 1,
    "name": "Classic Italian",
    "isGlutenFree": false
  },
  {
    "id": 2,
    "name": "Veggie",
    "isGlutenFree": true
  },
  {
    "id": 3,
    "name": "Hawaiian",
    "isGlutenFree": false
  }
]

## Part 2 - Sales Summary Function

void GenerateSalesReport(
    IEnumerable<string> salesFiles,
    string salesTotalDir
)
{
    double totalSales = 0;

    StringBuilder report = new StringBuilder();

    report.AppendLine("Sales Summary");
    report.AppendLine("----------------------------");

    List<string> details = new List<string>();

    foreach (var file in salesFiles)
    {
        string salesJson = File.ReadAllText(file);

        SalesData? data =
            JsonConvert.DeserializeObject<SalesData?>(salesJson);

        double fileTotal = data?.Total ?? 0;

        totalSales += fileTotal;

        string fileName = Path.GetFileName(file);

        details.Add($"{fileName}: {fileTotal:C}");
    }

    report.AppendLine($"Total Sales: {totalSales:C}");
    report.AppendLine();
    report.AppendLine("Details:");

    foreach (var detail in details)
    {
        report.AppendLine($"  {detail}");
    }

    File.WriteAllText(
        Path.Combine(salesTotalDir, "sales-summary.txt"),
        report.ToString()
    );
}