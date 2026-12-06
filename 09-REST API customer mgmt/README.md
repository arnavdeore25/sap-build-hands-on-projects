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

