# 🌐 REST API Integration – SAP Build Apps

## Scenario

You want to fetch and display data from an external REST API in a SAP Build Apps application instead of manually entering data.

## Solution

This project demonstrates how to integrate **JSONPlaceholder REST API** with SAP Build Apps to retrieve posts and display them dynamically using data binding and the Repeat component.

## 🔗 API Details

**API Provider:** JSONPlaceholder
**Base URL:**
`https://jsonplaceholder.typicode.com`

**Endpoint:**
`GET https://jsonplaceholder.typicode.com/posts`

**Authentication:** Not Required

**Response:** JSON

**Description:** Retrieves a collection of 100 sample posts containing post ID, user ID, title, and body.

**Single Post Endpoint:**

`GET https://jsonplaceholder.typicode.com/posts/{id}`

Example:

`https://jsonplaceholder.typicode.com/posts/1`

## ✨ Features

- Integrates an external REST API.
- Fetches posts dynamically using GET requests.
- Displays post ID and title in a repeated list.
- Uses data binding to display API response data.
- Demonstrates navigation between pages.
- Displays complete details of a selected post using page parameters.

## 🛠️ Built With

- SAP Build Apps
- REST API Integration
- JSONPlaceholder API
- GET Request
- Repeat Component
- Page Parameters
- Data Binding

## 📌 Purpose

This project was created as a hands-on learning exercise to understand REST API integration, data retrieval, dynamic list generation, and page navigation in SAP Build Apps.