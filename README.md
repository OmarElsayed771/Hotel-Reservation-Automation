# Hotel Reservation Automation

A UiPath RPA project that automates hotel search, data extraction, filtering, ranking, and recommendation reporting using a Dispatcher–Performer–Reporter architecture.

**Repository:** https://github.com/OmarElsayed771/Hotel-Reservation-Automation

## Overview

The automation processes hotel-search requests, collects hotel information from Booking.com, evaluates the extracted results, and generates an Excel file containing the recommended hotels.

The solution is organized into three automation components:

- **Dispatcher** — prepares and submits hotel-search transactions to an Orchestrator queue.
- **Performer** — processes queue transactions, searches for hotels, extracts hotel information, filters invalid records, ranks the remaining hotels, extracts addresses for the selected hotels, and generates the recommendation report.
- **Reporter** — handles the reporting component of the overall solution.

The exact responsibilities and workflows are defined by the XAML files in each project folder.

## Main Features

- Queue-based transaction processing through UiPath Orchestrator.
- Hotel search using destination, check-in/check-out dates, traveller count, room count, and selection criteria.
- Extraction of hotel details, including hotel name, URL, price, guest score, review information, and review count.
- Filtering of incomplete or invalid hotel records.
- Hotel ranking according to the requested selection criterion, such as Cheapest or Quality (highest score).
- Selection of the top three recommended hotels.
- Address extraction for the selected hotels.
- Excel recommendation report generation.
- Separate output folder for each transaction, based on the customer's first and last name.

## Repository Structure

```text
Hotel-Reservation-Automation/
├── dispatacher/
├── performer/
├── reporter/
├── .gitignore
└── README.md
```

Each component folder contains its corresponding UiPath project and workflows.

> Note: The repository currently uses the folder name `dispatacher`. The spelling is retained here to match the existing repository structure.

## Output

The Performer generates an Excel recommendation file for each processed transaction. Output is organized by customer:

```text
Data/
└── Output/
    └── FirstName_LastName/
        └── Recommended.xlsx
```

For example: `Data/Output/Ahmed_Ali/Recommended.xlsx`.

Generated output files are local runtime artifacts and may be excluded from version control.

## Requirements

- Windows
- UiPath Studio
- Access to a UiPath Orchestrator tenant
- An Orchestrator queue configured with the transaction fields expected by the Dispatcher and Performer
- Browser access and the browser extension/configuration required by the UI automation workflows
- Required UiPath activity packages listed in each project's `project.json`

Package versions can vary by project. Open the relevant UiPath project in Studio and restore its dependencies before running it.

## Queue Data

The Performer uses transaction data containing the hotel-search inputs required by the workflows:

| Field | Description |
|---|---|
| `Destination` | Destination for the hotel search |
| `TravellerCount` | Number of travellers |
| `RoomCount` | Number of rooms |
| `Criteria` | Hotel ranking criterion |
| `CheckIn` | Check-in date |
| `CheckOut` | Check-out date |
| `FirstName` | Customer's first name, used in the output folder name |
| `LastName` | Customer's last name, used in the output folder name |

Queue field names must match the keys referenced in the workflows. Update workflow mappings if the Orchestrator schema uses different names.

## How to Run

1. Clone or download this repository.
2. Open the required UiPath project folder in UiPath Studio.
3. Restore the dependencies shown in `project.json`.
4. Configure the project with the appropriate Orchestrator connection and queue.
5. Verify that the queue contains transactions with all required fields.
6. Confirm that the browser and UI automation environment are configured.
7. Run the automation according to the Dispatcher, Performer, and Reporter workflow design.
8. Check the generated Excel report under `Data/Output/FirstName_LastName/`.

The automation may require selector or browser-setting adjustments if the Booking.com page structure changes.

## Important Notes

- Do not commit passwords, access tokens, Orchestrator credentials, or other secrets.
- Do not commit personal or production transaction data.
- Keep generated reports and temporary files out of version control unless intentionally included as sample files.
- Use test transactions when validating changes.
- Website layouts and selectors can change; review the UI automation selectors if extraction stops working.

## Collaboration

Contributions and improvements should be made through Git branches and pull requests where appropriate. Test workflow changes before merging them into the main branch.

## License

No license has been specified for this repository. All rights remain with the respective project contributors unless a license is added.
