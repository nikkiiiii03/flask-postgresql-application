# Technical Overview

## Application Architecture

The Flask application factory configures the application. Routes enforce staff sign-in for sales workflows, validate form inputs, and pass values to the data-access module. Jinja renders server-side pages. The `psycopg2` driver binds query parameters and returns results from PostgreSQL.

[![Flask application architecture showing staff requests, validation, SQL access, PostgreSQL and Jinja responses](../assets/diagrams/application-architecture.png)](../assets/diagrams/application-architecture.png)

<details>
<summary>Mermaid source</summary>

```text
flowchart TD
    browser[Staff browser]
    routes[Flask routes]
    checks[Session and form validation]
    queries[SQL data access with psycopg2]
    database[(PostgreSQL)]
    templates[Jinja templates]

    browser -->|Request or form submission| routes
    routes --> checks
    checks --> queries
    queries <-->|Queries and results| database
    queries --> routes
    routes --> templates
    templates -->|Rendered HTML| browser
```

</details>

## Database Relationships

Each model belongs to a make, and each listing identifies a model. A sold listing is associated with a buyer and a salesperson. These relationships let the application aggregate vehicle records for the summary and show the participants in each completed sale.

[![Database relationships between vehicle make, model, listing, buyer and salesperson](../assets/diagrams/database-relationships.png)](../assets/diagrams/database-relationships.png)

<details>
<summary>Mermaid source</summary>

```text
erDiagram
    "Vehicle make" ||..o{ "Vehicle model" : has
    "Vehicle model" ||..o{ "Vehicle listing" : identifies
    "Buyer" |o..o{ "Vehicle listing" : purchases
    "Salesperson" |o..o{ "Vehicle listing" : handles
```

</details>

## Salesperson Workflow

Successful sign-in opens the sales summary. From there, staff can open a model’s listings, use keyword search, or add a vehicle. An existing listing opens the sale form. Staff can submit all sale details to record a sale, or clear them to return the vehicle to available. The search period applies to sold listings. The summary aggregates the full inventory and sales history.

[![Salesperson workflow from sign-in and summary to search, listing creation and sale updates](../assets/diagrams/salesperson-workflow.png)](../assets/diagrams/salesperson-workflow.png)

<details>
<summary>Mermaid source</summary>

```text
flowchart TD
    signin[Sign in] --> summary[Review sales by make and model]
    summary -->|Select a model or enter a keyword| listings[View matching listings]
    summary -->|Add a vehicle| new[Submit vehicle details]
    new --> available[Create an available listing]
    listings -->|Open a listing| update[Edit sale details]
    update -->|Enter all sale details| sold[Record the sale]
    update -->|Clear all sale details| reopen[Return the vehicle to available]
```

</details>

PostgreSQL handles joins, aggregation, and sales filtering. The application handles form and session validation, converts date inputs to calendar dates, and renders results in `DD-MM-YYYY` format.
