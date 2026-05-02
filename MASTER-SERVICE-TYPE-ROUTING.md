# Master Service Type - Routing Configuration

## Routes Added

The following routes have been added to the Platform Admin routing configuration:

### 1. List Page

**Path**: `/platform-admin/master-service-types`  
**Component**: `ServiceTypeMasterListComponent`  
**Title**: "Master Service Types"  
**Guards**: `presentationGuard`, `menuAccessGuard`

**Description**: Displays list of all master service types with filters, search, and CRUD actions.

### 2. Create Page

**Path**: `/platform-admin/master-service-types/create`  
**Component**: `ServiceTypeMasterFormComponent`  
**Title**: "Create Master Service Type"  
**Guards**: `presentationGuard`, `menuAccessGuard`

**Description**: Form to create a new master service type with schema definition and default values.

### 3. Edit Page

**Path**: `/platform-admin/master-service-types/:id/edit`  
**Component**: `ServiceTypeMasterFormComponent`  
**Title**: "Edit Master Service Type"  
**Guards**: `presentationGuard`, `menuAccessGuard`

**Description**: Form to edit an existing master service type. Loads master data by ID.

## Navigation

### From Menu

Add menu item to Platform Admin sidebar:

```typescript
{
  label: 'Master Service Types',
  icon: 'pi pi-database',
  routerLink: '/platform-admin/master-service-types',
  visible: true
}
```

### Programmatic Navigation

#### Navigate to List

```typescript
this.router.navigate(["/platform-admin/master-service-types"]);
```

#### Navigate to Create

```typescript
this.router.navigate(["/platform-admin/master-service-types/create"]);
```

#### Navigate to Edit

```typescript
const masterId = "some-guid";
this.router.navigate([
  "/platform-admin/master-service-types",
  masterId,
  "edit",
]);
```

## Route Guards

### presentationGuard

- Ensures user is authenticated
- Checks user has appropriate role (Platform Admin)

### menuAccessGuard

- Validates user has permission to access this menu item
- Checks against RBAC menu configuration

## Breadcrumbs

### List Page

```
Home > Master Service Types
```

### Create Page

```
Home > Master Service Types > Create
```

### Edit Page

```
Home > Master Service Types > Edit: {masterName}
```

## URL Parameters

### Edit Route

- **Parameter**: `id` (string, required)
- **Type**: GUID
- **Example**: `/platform-admin/master-service-types/123e4567-e89b-12d3-a456-426614174000/edit`

## Query Parameters

### List Page (Optional)

- `serviceType` (string): Filter by service type (hotel, flight, visa)
- `isActive` (boolean): Filter by active status
- `page` (number): Current page number
- `pageSize` (number): Items per page

**Example**:

```
/platform-admin/master-service-types?serviceType=hotel&isActive=true&page=1&pageSize=10
```

## Route Configuration File

**Location**: `tour-and-travel-frontend/src/app/features/platform-admin/platform-admin.routes.ts`

**Added Routes**:

```typescript
{
  path: 'master-service-types',
  loadComponent: () => import('../admin/master-service-type/components/service-type-master-list/service-type-master-list.component').then(m => m.ServiceTypeMasterListComponent),
  canActivate: [presentationGuard, menuAccessGuard],
  title: 'Master Service Types'
},
{
  path: 'master-service-types/create',
  loadComponent: () => import('../admin/master-service-type/components/service-type-master-form/service-type-master-form.component').then(m => m.ServiceTypeMasterFormComponent),
  canActivate: [presentationGuard, menuAccessGuard],
  title: 'Create Master Service Type'
},
{
  path: 'master-service-types/:id/edit',
  loadComponent: () => import('../admin/master-service-type/components/service-type-master-form/service-type-master-form.component').then(m => m.ServiceTypeMasterFormComponent),
  canActivate: [presentationGuard, menuAccessGuard],
  title: 'Edit Master Service Type'
}
```

## Access Control

### Required Permissions

- **View List**: `master_service_types.view`
- **Create**: `master_service_types.create`
- **Edit**: `master_service_types.edit`
- **Delete**: `master_service_types.delete`

### User Types with Access

- **Platform Admin**: Full access (CRUD)
- **Agency Admin**: No access (platform-level feature only)
- **Supplier**: No access (platform-level feature only)

## Testing Routes

### Manual Testing

1. Login as Platform Admin
2. Navigate to `/platform-admin/master-service-types`
3. Verify list page loads with data
4. Click "Create Master" button
5. Verify create form loads
6. Fill form and submit
7. Verify redirect to list page
8. Click "Edit" on a master
9. Verify edit form loads with data
10. Update and submit
11. Verify redirect to list page

### E2E Testing

```typescript
describe("Master Service Type Routes", () => {
  it("should navigate to list page", () => {
    cy.visit("/platform-admin/master-service-types");
    cy.url().should("include", "/master-service-types");
    cy.contains("Master Service Types").should("be.visible");
  });

  it("should navigate to create page", () => {
    cy.visit("/platform-admin/master-service-types/create");
    cy.url().should("include", "/create");
    cy.contains("Create Master Service Type").should("be.visible");
  });

  it("should navigate to edit page", () => {
    const masterId = "test-guid";
    cy.visit(`/platform-admin/master-service-types/${masterId}/edit`);
    cy.url().should("include", "/edit");
    cy.contains("Edit Master Service Type").should("be.visible");
  });
});
```

## Related Documentation

- [Master Service Type Management](./MASTER-SERVICE-TYPE-MANAGEMENT.md)
- [Supplier Integration](./MASTER-SERVICE-TYPE-SUPPLIER-INTEGRATION.md)
- [Platform Admin Routes](../tour-and-travel-frontend/src/app/features/platform-admin/platform-admin.routes.ts)
