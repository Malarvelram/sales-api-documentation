# ERP Integration API Documentation – Sample Project

This repository contains a sample API documentation project created to demonstrate developer documentation skills.

The documentation simulates an ERP integration scenario where external systems interact with an ERP platform to create and retrieve sales orders and check inventory.

This project demonstrates:

- REST API documentation structure
- Endpoint documentation
- Request and response examples
- Error handling
- Markdown-based documentation workflow (Docs-as-Code)

---

## Table of Contents

1. Overview  
2. Base URL  
3. Authentication  
4. API Endpoints  
5. Create Sales Order  
6. Get Sales Order  
7. Check Inventory  
8. Error Handling  
9. Status Codes  
10. Integration Flow  
11. About This Project  

---

# Overview

The Sales API allows external systems to interact with an ERP system to manage sales orders and inventory data.

Developers can use this API to:

- Create sales orders  
- Retrieve sales order details  
- Check item inventory  

This sample documentation demonstrates how REST APIs are documented for ERP integrations.

---

# Base URL


https://api.erp-example.com


All API requests should be sent to this base URL.

---

# Authentication

All API requests require authentication using a **Bearer token**.

Include the token in the request header.

Example:


Authorization: Bearer <access_token>


If the authentication token is missing or invalid, the system returns a **401 Unauthorized** response.

---

# API Endpoints

| Method | Endpoint | Description |
|------|------|------|
| POST | /salesorders | Create a new sales order |
| GET | /salesorders/{orderId} | Retrieve an existing sales order |
| GET | /inventory/{itemId} | Retrieve inventory information for an item |

---

# Create Sales Order

Creates a new sales order in the ERP system.

## Endpoint


POST /salesorders


## Request Example
```json
{
  "customerId": "CUST100",
  "itemId": "ITEM200",
  "quantity": 10
}
```
## Response Example

```json
{
  "orderId": "SO1025",
  "status": "Created",
  "message": "Sales order created successfully"
}
```
# Get Sales Order

Retrieves details of an existing sales order.

## Endpoint

GET /salesorders/{orderId}

## Request Example:

GET /salesorders/SO1025

## Response Example

```json
{
  "orderId": "SO1025",
  "customerId": "CUST100",
  "itemId": "ITEM200",
  "quantity": 10,
  "status": "Confirmed"
}
```
# Check Inventory

Returns the available inventory quantity for an item.

## Endpoint
GET /inventory/{itemId}

## Request Example

GET /inventory/ITEM200

## Response Example
```json
{
  "itemId": "ITEM200",
  "description": "Orange Juice 1L",
  "availableQuantity": 250
}
```
# Error Handling

If a request fails, the API returns an error message in JSON format.

Example error response:
```json
{
  "error": {
    "code": "ItemNotFound",
    "message": "The specified item does not exist."
  }
}
```
# Status Codes
|Code|	Description|
|---|---|
|200|	Request successful|
|201|	Resource created|
|400|	Invalid request|
|401|	Unauthorized|
|404|	Resource not found|
|500|	Internal server error|

# Integration Flow

The following diagram illustrates how an external application interacts with the ERP API.

```
External Application
        ↓
      ERP API
        ↓
    ERP Database
```

External systems send API requests to the ERP API. The API processes the request and retrieves or updates data in the ERP system.

# About This Project

This project demonstrates how API documentation is written for ERP integrations. It includes endpoint descriptions, request examples, response examples, and error handling.

The documentation is written using Markdown, following a Docs-as-Code approach, commonly used for developer documentation.

# Author

Created by Malarvizhi Velram – Senior Technical Writer specializing in ERP documentation and developer documentation.
