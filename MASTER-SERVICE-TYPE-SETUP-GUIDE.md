# Master Service Type Management - Setup & Testing Guide

## Quick Start

This guide will help you set up and test the Master Service Type Management module.

---

## Prerequisites

- ✅ Backend: .NET 8 SDK installed
- ✅ Frontend: Node.js 18+ and Angular CLI installed
- ✅ Database: PostgreSQL 16 running
- ✅ Platform Admin user account

---

## Step 1: Database Migration

Run the migration script to create the `service_type_masters` table and add the foreign key to `supplier_services`.

```bash
# Navigate to backend directory
cd travel-and-tour-backend

# Run migration using EF Core
dotnet ef migrations add AddServiceTypeMasterEntity --project TourTravel.Infrastructure --startup-project TourTravel.API

# Apply migration
dotnet ef database update --project TourTravel.Infrastructure --startup-project TourTravel.API
```

**OR** run the SQL script directly:

```bash
psql -U your_user -d your_database -f TourTravel.Infrastructure/Data/Migrations/AddServiceTypeMasterEntity.sql
```

**Verify Migration**:

```sql
-- Check if table exists
SELECT * FROM information_schema.tables WHERE table_name = 'service_type_masters';

-- Check if foreign key added
SELECT * FROM information_schema.columns
WHERE table_name = 'supplier_services' AND column_name = 'service_type_master_id';
```

---

## Step 2: Backend Setup

The service is already registered in `Program.cs`. Just rebuild and run:

```bash
cd travel-and-tour-backend/TourTravel.API

# Restore packages
dotnet restore

# Build
dotnet build

# Run
dotnet run
```

**Verify Backend**:

- API should be running on `https://localhost:5001` (or your configured port)
- Swagger UI: `https://localhost:5001/swagger`
- Look for `/api/admin/service-type-master` endpoints

---

## Step 3: Frontend Setup

### 3.1 Add Routing (Manual Step Required)

You need to manually add the route to your admin routing module:

**File**: `tour-and-travel-frontend/src/app/features/admin/admin-routing.module.ts` (or wherever admin routes are defined)

```typescript
import { ServiceTypeMasterListComponent } from "./components/service-type-master-list/service-type-master-list.component";

const routes: Routes = [
  // ... existing routes
  {
    path: "service-type-master",
    component: ServiceTypeMasterListComponent,
    canActivate: [PlatformAdminGuard], // or your auth guard
    data: { title: "Service Type Masters" },
  },
];
```

### 3.2 Add Menu Item (Manual Step Required)

Add menu item to admin sidebar:

**File**: `tour-and-travel-frontend/src/app/features/admin/admin-layout.component.ts` (or your menu config)

```typescript
{
  label: 'Master Service Type',
  icon: 'pi pi-database',
  routerLink: ['/admin/service-type-master'],
  visible: true // or check for Platform Admin role
}
```

### 3.3 Run Frontend

```bash
cd tour-and-travel-frontend

# Install dependencies (if needed)
npm install

# Run development server
npm start
```

**Verify Frontend**:

- App should be running on `http://localhost:4200`
- Login as Platform Admin
- Navigate to `/admin/service-type-master`

---

## Step 4: Testing

### 4.1 Test Backend API (Using Swagger or Postman)

#### Test 1: Create Master

```http
POST https://localhost:5001/api/admin/service-type-master
Authorization: Bearer YOUR_TOKEN
Content-Type: application/json

{
  "serviceType": "hotel",
  "name": "Standard 3-Star Hotel Mecca",
  "description": "Standard package for 3-star hotels in Mecca with full board",
  "schemaDefinition": "[{\"fieldName\":\"hotelName\",\"fieldType\":\"string\",\"label\":\"Hotel Name\",\"required\":true},{\"fieldName\":\"starRating\",\"fieldType\":\"number\",\"label\":\"Star Rating\",\"required\":true},{\"fieldName\":\"roomType\",\"fieldType\":\"enum\",\"label\":\"Room Type\",\"required\":true,\"options\":[\"Single\",\"Double\",\"Triple\",\"Quad\"]},{\"fieldName\":\"mealPlan\",\"fieldType\":\"enum\",\"label\":\"Meal Plan\",\"required\":false,\"options\":[\"Room Only\",\"Breakfast\",\"Half Board\",\"Full Board\"]}]",
  "defaultValues": "{\"starRating\":3,\"mealPlan\":\"Full Board\",\"locationCity\":\"Mecca\",\"locationCountry\":\"Saudi Arabia\"}"
}
```

**Expected Response**: 201 Created with master object

#### Test 2: Get All Masters

```http
GET https://localhost:5001/api/admin/service-type-master
Authorization: Bearer YOUR_TOKEN
```

**Expected Response**: 200 OK with array of masters

#### Test 3: Get Masters by Service Type

```http
GET https://localhost:5001/api/admin/service-type-master?serviceType=hotel&isActive=true
Authorization: Bearer YOUR_TOKEN
```

**Expected Response**: 200 OK with filtered array

#### Test 4: Update Master

```http
PUT https://localhost:5001/api/admin/service-type-master/{id}
Authorization: Bearer YOUR_TOKEN
Content-Type: application/json

{
  "id": "your-master-id",
  "name": "Updated Name",
  "description": "Updated description",
  "schemaDefinition": "...",
  "defaultValues": "...",
  "isActive": true
}
```

**Expected Response**: 200 OK with updated master

#### Test 5: Deactivate Master

```http
DELETE https://localhost:5001/api/admin/service-type-master/{id}
Authorization: Bearer YOUR_TOKEN
```

**Expected Response**: 204 No Content

---

### 4.2 Test Frontend UI

#### Test Scenario 1: Create Hotel Master

1. Login as Platform Admin
2. Navigate to "Master Service Type" menu
3. Click "Create New Master" button
4. **Basic Info Tab**:
   - Service Type: Hotel
   - Name: "Standard 3-Star Hotel Mecca"
   - Description: "Standard package for 3-star hotels"
5. **Schema Definition Tab**:
   - Add field: `hotelName` (string, required)
   - Add field: `starRating` (number, required)
   - Add field: `roomType` (enum, required, options: Single, Double, Triple, Quad)
   - Add field: `mealPlan` (enum, optional, options: Room Only, Breakfast, Half Board, Full Board)
6. **Default Values Tab**:
   - starRating: 3
   - mealPlan: Full Board
7. Click "Create"
8. **Expected**: Success toast, master appears in table

#### Test Scenario 2: Filter Masters

1. In the list page, use filters:
   - Service Type: Hotel
   - Status: Active
2. **Expected**: Table shows only active hotel masters

#### Test Scenario 3: Edit Master

1. Click "Edit" button on a master
2. Modify name or description
3. Add a new field in schema
4. Update default values
5. Click "Update"
6. **Expected**: Success toast, changes reflected in table

#### Test Scenario 4: Deactivate Master

1. Click "Deactivate" button on a master
2. Confirm in dialog
3. **Expected**: Success toast, master status changes to "Inactive"

#### Test Scenario 5: Validation

1. Try to create master without required fields
2. **Expected**: Validation errors shown
3. Try to create duplicate field names in schema
4. **Expected**: "Duplicate field name" error shown
5. Try to create master with invalid field name (e.g., "field name" with space)
6. **Expected**: "Only alphanumeric and underscore allowed" error

---

### 4.3 Test Edge Cases

#### Edge Case 1: Duplicate Master Name

```http
POST /api/admin/service-type-master
{
  "serviceType": "hotel",
  "name": "Standard 3-Star Hotel Mecca",  // Same name as existing
  ...
}
```

**Expected**: 409 Conflict with error message

#### Edge Case 2: Invalid Service Type

```http
POST /api/admin/service-type-master
{
  "serviceType": "invalid",  // Not hotel, flight, or visa
  ...
}
```

**Expected**: 400 Bad Request with validation error

#### Edge Case 3: Invalid JSON in Schema

```http
POST /api/admin/service-type-master
{
  "schemaDefinition": "not valid json",
  ...
}
```

**Expected**: 400 Bad Request with JSON validation error

#### Edge Case 4: Empty Schema

Try to create master with empty schema array `[]`

**Expected**: Should allow (edge case - might want to add validation)

---

## Step 5: Sample Data

Here are some sample masters you can create for testing:

### Sample 1: Hotel Master

```json
{
  "serviceType": "hotel",
  "name": "Standard 3-Star Hotel Mecca",
  "description": "Standard package for 3-star hotels in Mecca with full board",
  "schemaDefinition": "[{\"fieldName\":\"hotelName\",\"fieldType\":\"string\",\"label\":\"Hotel Name\",\"required\":true},{\"fieldName\":\"starRating\",\"fieldType\":\"number\",\"label\":\"Star Rating\",\"required\":true},{\"fieldName\":\"roomType\",\"fieldType\":\"enum\",\"label\":\"Room Type\",\"required\":true,\"options\":[\"Single\",\"Double\",\"Triple\",\"Quad\"]},{\"fieldName\":\"mealPlan\",\"fieldType\":\"enum\",\"label\":\"Meal Plan\",\"required\":false,\"options\":[\"Room Only\",\"Breakfast\",\"Half Board\",\"Full Board\"]},{\"fieldName\":\"distanceToHaram\",\"fieldType\":\"number\",\"label\":\"Distance to Haram (meters)\",\"required\":false}]",
  "defaultValues": "{\"starRating\":3,\"mealPlan\":\"Full Board\",\"locationCity\":\"Mecca\",\"locationCountry\":\"Saudi Arabia\"}"
}
```

### Sample 2: Flight Master

```json
{
  "serviceType": "flight",
  "name": "Economy Class Round Trip",
  "description": "Standard economy class round trip flight",
  "schemaDefinition": "[{\"fieldName\":\"airline\",\"fieldType\":\"string\",\"label\":\"Airline\",\"required\":true},{\"fieldName\":\"flightClass\",\"fieldType\":\"enum\",\"label\":\"Flight Class\",\"required\":true,\"options\":[\"Economy\",\"Business\",\"First Class\"]},{\"fieldName\":\"departureAirport\",\"fieldType\":\"string\",\"label\":\"Departure Airport\",\"required\":true},{\"fieldName\":\"arrivalAirport\",\"fieldType\":\"string\",\"label\":\"Arrival Airport\",\"required\":true},{\"fieldName\":\"baggage\",\"fieldType\":\"number\",\"label\":\"Baggage Allowance (kg)\",\"required\":false}]",
  "defaultValues": "{\"flightClass\":\"Economy\",\"baggage\":30,\"arrivalAirport\":\"JED\"}"
}
```

### Sample 3: Visa Master

```json
{
  "serviceType": "visa",
  "name": "Umrah Visa 30 Days",
  "description": "Standard Umrah visa valid for 30 days",
  "schemaDefinition": "[{\"fieldName\":\"visaType\",\"fieldType\":\"enum\",\"label\":\"Visa Type\",\"required\":true,\"options\":[\"Umrah\",\"Hajj\",\"Tourist\"]},{\"fieldName\":\"validityDays\",\"fieldType\":\"number\",\"label\":\"Validity (days)\",\"required\":true},{\"fieldName\":\"processingDays\",\"fieldType\":\"number\",\"label\":\"Processing Time (days)\",\"required\":true},{\"fieldName\":\"entryType\",\"fieldType\":\"enum\",\"label\":\"Entry Type\",\"required\":true,\"options\":[\"Single\",\"Multiple\"]}]",
  "defaultValues": "{\"visaType\":\"Umrah\",\"validityDays\":30,\"processingDays\":7,\"entryType\":\"Single\",\"locationCountry\":\"Saudi Arabia\"}"
}
```

---

## Step 6: Troubleshooting

### Issue 1: 401 Unauthorized

**Cause**: Not logged in as Platform Admin or token expired

**Solution**:

- Ensure you're logged in with Platform Admin role
- Check token in Authorization header
- Verify role claim in JWT token

### Issue 2: 404 Not Found on API

**Cause**: Backend not running or wrong URL

**Solution**:

- Check backend is running: `dotnet run`
- Verify API URL in `environment.ts`
- Check Swagger UI for correct endpoint path

### Issue 3: CORS Error

**Cause**: Frontend and backend on different origins

**Solution**:

- Check CORS configuration in `Program.cs`
- Ensure frontend origin is allowed
- Check browser console for CORS error details

### Issue 4: Component Not Found

**Cause**: Route not registered or component not imported

**Solution**:

- Verify route added to routing module
- Check component is imported in routes
- Ensure component is standalone or declared in module

### Issue 5: Schema/Default Values Not Saving

**Cause**: JSON serialization issue

**Solution**:

- Check browser console for errors
- Verify JSON.stringify is working
- Check network tab for request payload
- Ensure backend receives valid JSON strings

---

## Step 7: Next Steps

After successful testing:

1. ✅ **Implement Supplier Integration** (Task 25.7)
   - Add master selector to supplier service form
   - Implement auto-fill logic
   - Add visual indicators for overridden fields

2. ✅ **Write Unit Tests** (Task 25.6)
   - Backend: ServiceTypeMasterService tests
   - Frontend: Component tests

3. ✅ **Write Property Tests** (Task 25.3)
   - Uniqueness validation test with FsCheck

4. ✅ **Final Checkpoint** (Task 25.8)
   - Verify all functionality
   - Performance testing
   - Security audit

---

## Support

If you encounter issues:

1. Check this guide's troubleshooting section
2. Review implementation status document
3. Check backend logs for errors
4. Check browser console for frontend errors
5. Verify database migration applied correctly

---

**Last Updated**: May 2, 2026  
**Version**: 1.0.0
