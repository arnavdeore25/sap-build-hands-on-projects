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


## Purpose

This project was created as a hands-on learning exercise to understand external REST API integration in SAP Build Apps. It demonstrates how a low-code frontend can connect to a Xano backend and perform complete customer CRUD operations.