# Customer Management with Xano REST API - SAP Build Apps

## Scenario

You want to build a customer management application that retrieves, creates, updates, and deletes customer records through an external REST API.

This project uses **SAP Build Apps** for the user interface and **Xano** as the API and backend provider. It demonstrates how to configure a direct REST integration, store API responses in data variables, and use page variables when navigating between customer screens.

## Solution

The application provides a customer list with a form for creating new customers. Existing customers can be selected from the list to open a details page, where their email address can be updated or the customer record can be deleted.

The app uses Xano API resources for CRUD operations and SAP Build Apps data variables to keep the UI synchronized with the customer data returned by the REST API.


## Features

- Create customer records with name and email
- Display customers in a repeatable list
- Open a customer details page from the list
- Update a customer's email address
- Delete a selected customer
- Show success messages after API actions
- Use Xano as an external REST API backend
- Use SAP Build Apps data variables and page variables
- Demonstrate POST, GET, PUT, and DELETE REST requests

## Xano API Details

**API Provider:** Xano

**API Resource:** `Xano`

**Example Base URL:**
`https://x8ki-letl-twmt.n7.xano.io/api/ieMMuYy91`

**Example Create Endpoint:**
`POST https://x8ki-letl-twmt.n7.xano.io/api/ieMMuYy91/customer_new`

The create request sends customer fields such as name and email to Xano. The project is configured with additional GET, PUT, and DELETE REST resources for reading and managing customer records.

> Replace the example API URLs and endpoints with the URLs generated for your own Xano workspace and API group.

## Data Model

Each customer record contains:

- `Name`
- `Email`

Typical API operations used by the application:

| Operation | Method | Purpose |
|---|---|---|
| Get customers | GET | Retrieve all customer records |
| Create customer | POST | Add a customer with name and email |
| Get customer | GET | Retrieve a selected customer record |
| Update customer | PUT | Update the customer's email or other fields |
| Delete customer | DELETE | Remove the selected customer record |

## SAP Build Apps Implementation

The project uses the following SAP Build Apps concepts:

- Direct REST API integration
- Xano data resource
- Data variables
- Page variables
- Create record action
- Component tap event
- Repeat/list binding
- Navigation and page data
- Success toast dialog

The main screen contains the customer name and email input fields, a **Create** button, and a list of existing customer records. Selecting a customer navigates to the details page, where the selected record is available for update or deletion.

## Screenshots

### Customer Home and Create Screen

![Customer home screen](screenshots/app/home%20screen.png)

### Create Customer

![Create customer](screenshots/app/create.png)

### Update and Delete Customer

![Update customer](screenshots/app/update.png)

### Xano REST Integration Configuration

![REST API configuration](screenshots/lobby/config.png)

### Data Variables

![Customer data variables](screenshots/lobby/Data%20variables.png)

### Page Variables

![Customer page variables](screenshots/lobby/Page%20variables.png)

### Application Logic Canvas

![Customer application logic](screenshots/lobby/canvas.png)

## Setup

1. Create a Xano workspace and database table for customers.
2. Add `name` and `email` fields to the customer table.
3. Create Xano API endpoints for:
   - Getting customer records
   - Creating a customer
   - Getting one customer
   - Updating a customer
   - Deleting a customer
4. Import `REST API customer mgmt.mtar` into SAP Build Apps.
5. Open the **Integrations** tab.
6. Configure the REST API resource using the Xano API base URL.
7. Add the required endpoints and HTTP methods.
8. Map the API response fields to the customer data variables.
9. Update the create, update, and delete logic to use the configured Xano resources.
10. Preview the application and test the complete CRUD flow.

## Built With

- SAP Build Apps
- Xano
- Direct REST API Integration
- JavaScript Object Notation (JSON)
- GET, POST, PUT, and DELETE Requests
- Data Variables
- Page Variables
- Logic Canvas
- Data Binding

## Project File

- `REST API customer mgmt.mtar` - Exported SAP Build Apps project

## Purpose

This project was created as a hands-on learning exercise to understand external REST API integration in SAP Build Apps. It demonstrates how a low-code frontend can connect to a Xano backend and perform complete customer CRUD operations.