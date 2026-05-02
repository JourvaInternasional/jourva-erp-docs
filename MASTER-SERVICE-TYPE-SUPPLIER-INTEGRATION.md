# Master Service Type - Supplier Integration Documentation

## Overview

This document describes the integration between Master Service Type Management (Platform Admin feature) and Supplier Service Form. This integration allows suppliers to auto-fill service details from pre-defined master data templates, reducing manual data entry and ensuring consistency.

## Architecture

### Frontend Components

#### 1. Master Selector Modal Component

**Location**: `tour-and-travel-frontend/src/app/features/supplier/components/master-selector-modal/`

**Purpose**: Modal dialog for browsing and selecting master data templates

**Features**:

- Grid layout displaying available masters
- Service type badges with color coding
- Master name, description, and metadata display
- "Select" button per master card
- "Manual Entry" option to skip master selection
- Empty state when no masters available

**Inputs**:

- `visible` (boolean): Show/hide modal
- `availableMasters` (ServiceTypeMaster[]): List of available masters
- `serviceType` (string): Current service type for filtering

**Outputs**:

- `masterSelected` (EventEmitter<ServiceTypeMaster>): Emitted when master is selected
- `manualEntry` (EventEmitter<void>): Emitted when user chooses manual entry
- `closeModal` (EventEmitter<void>): Emitted when modal is closed

#### 2. Service Form V2 Component Updates

**Location**: `tour-and-travel-frontend/src/app/features/supplier/components/service-form/service-form-v2.component.ts`

**New Properties**:

```typescript
availableMasters: ServiceTypeMaster[] = [];
selectedMaster: ServiceTypeMaster | null = null;
showMasterSelectorModal = false;
loadingMasters = false;
masterDefaultValues: any = {};
```

**New Methods**:

- `fetchAvailableMasters(serviceType: string)`: Fetch masters for selected service type
- `onOpenMasterSelector()`: Open master selector modal
- `onSelectMaster(master: ServiceTypeMaster)`: Handle master selection and auto-fill form
- `onManualEntry()`: Handle manual entry mode
- `onClearMaster()`: Clear selected master and reset form
- `canShowMasterSelector`: Getter to check if master selector should be shown

**Integration Flow**:

1. User selects service type (hotel, flight, or visa)
2. Component fetches available masters via `ServiceTypeMasterApiService`
3. If masters available, "Master Data Available" section appears
4. User clicks "Select from Master" → modal opens
5. User selects a master → form auto-fills with default values
6. User can override any field
7. On submit, `service_type_master_id` is sent to backend

#### 3. Dynamic Service Form Component Updates

**Location**: `tour-and-travel-frontend/src/app/shared/components/dynamic-service-form/dynamic-service-form.component.ts`

**New Input**:

```typescript
@Input() masterDefaultValues: any = {};
```

**New Methods**:

- `isFieldFromMaster(sectionKey, fieldKey)`: Check if field value comes from master (not overridden)
- `isFieldOverridden(sectionKey, fieldKey)`: Check if field value has been overridden
- `hasMasterData`: Getter to check if master data is available

**Visual Indicators**:

- **"From Master" badge** (purple): Field value matches master default value
- **"Overridden" badge** (orange): Field value has been changed from master default

### Backend Updates

#### 1. Command Updates

**CreateSupplierServiceCommand**:

```csharp
public Guid? ServiceTypeMasterId { get; set; }
```

**UpdateSupplierServiceCommand**:

```csharp
public Guid? ServiceTypeMasterId { get; set; }
```

#### 2. Handler Updates

**CreateSupplierServiceCommandHandler**:

- Accepts `ServiceTypeMasterId` from request
- Stores reference to master in `SupplierService` entity

**UpdateSupplierServiceCommandHandler**:

- Accepts `ServiceTypeMasterId` from request
- Updates reference to master in `SupplierService` entity

## User Workflow

### Scenario 1: Using Master Data

1. **Select Service Type**
   - User selects service type (e.g., "Hotel")
   - System fetches available masters for that type

2. **Master Data Available**
   - Purple section appears: "Master Data Available"
   - Button: "Select from Master"

3. **Browse Masters**
   - User clicks "Select from Master"
   - Modal opens showing available masters in grid layout
   - Each master shows: name, description, service type badge, created date, active status

4. **Select Master**
   - User clicks "Select" on desired master
   - Modal closes
   - Success notification: "Master data applied: {masterName}"
   - Service details form auto-fills with default values

5. **Override Fields (Optional)**
   - User can edit any field
   - Fields show visual indicators:
     - Purple "From Master" badge: Value unchanged from master
     - Orange "Overridden" badge: Value has been modified

6. **Submit**
   - User fills remaining required fields (name, price, etc.)
   - Clicks "Create Service"
   - Backend stores service with `service_type_master_id` reference

### Scenario 2: Manual Entry

1. **Select Service Type**
   - User selects service type
   - Master data section appears (if masters available)

2. **Skip Master Selection**
   - User clicks "Manual Entry" in modal footer
   - OR user ignores master section and proceeds directly to form

3. **Fill Form Manually**
   - User fills all service details manually
   - No visual indicators shown (no master data)

4. **Submit**
   - Backend stores service with `service_type_master_id = null`

### Scenario 3: Clear Master

1. **Master Already Selected**
   - User has selected a master
   - Info card shows selected master name and description

2. **Clear Master**
   - User clicks "X" button on master info card
   - Confirmation dialog: "Are you sure you want to clear the selected master?"
   - User confirms

3. **Form Reset**
   - Service details form resets to empty
   - Visual indicators disappear
   - User can select different master or continue manually

## Supported Service Types

Master data integration is available for:

- **Hotel** (`hotel`)
- **Flight** (`flight`)
- **Visa** (`visa`)

Other service types (transport, guide, insurance, etc.) do not support master data and will not show the master selector section.

## Visual Design

### Master Data Available Section

- **Background**: Purple-pink gradient (`from-purple-50 to-pink-50`)
- **Border**: Purple (`border-purple-200`)
- **Icon**: Database icon (`pi pi-database`)
- **Button**: Primary button with database icon

### Selected Master Info Card

- **Background**: White with purple border
- **Icon**: Green check circle (`pi pi-check-circle`)
- **Clear Button**: Red text button with X icon

### Visual Indicators (Field Badges)

- **From Master**: Purple background (`bg-purple-100`), purple text (`text-purple-700`)
- **Overridden**: Orange background (`bg-orange-100`), orange text (`text-orange-700`)

## API Integration

### Fetch Available Masters

```typescript
// Service: ServiceTypeMasterApiService
getMasters(serviceType?: string, isActive?: boolean): Observable<ServiceTypeMaster[]>

// Usage in component
this.masterApiService.getMasters(serviceType, true)
  .subscribe(masters => {
    this.availableMasters = masters;
  });
```

### Submit Service with Master Reference

```typescript
// Payload includes service_type_master_id
const serviceData = {
  service_type: "hotel",
  name: "Hotel Grand Makkah",
  // ... other fields
  service_type_master_id: this.selectedMaster?.id || null,
};

// Backend stores reference in SupplierService entity
```

## Error Handling

### No Masters Available

- Empty state shown in modal
- Message: "No master data available"
- Description: "No master templates found for {serviceType} service type"

### Failed to Load Masters

- Error notification: "Failed to load master data templates"
- `availableMasters` set to empty array
- User can continue with manual entry

### Master Selection Errors

- Handled gracefully with notifications
- User can retry or switch to manual entry

## Benefits

1. **Reduced Data Entry**: Suppliers can auto-fill forms from pre-defined templates
2. **Consistency**: Ensures service details follow platform standards
3. **Flexibility**: Suppliers can override any field as needed
4. **Transparency**: Visual indicators show which fields come from master
5. **Traceability**: Backend stores reference to master for audit purposes

## Future Enhancements

1. **Master Preview**: Show master schema and default values before selection
2. **Master Comparison**: Compare multiple masters side-by-side
3. **Master Recommendations**: Suggest best master based on supplier profile
4. **Master History**: Show which services were created from which masters
5. **Master Updates**: Notify suppliers when master templates are updated
6. **Bulk Import**: Create multiple services from single master with variations

## Testing Checklist

- [ ] Master selector modal opens and closes correctly
- [ ] Available masters fetched based on service type
- [ ] Master selection auto-fills form with default values
- [ ] Visual indicators show correctly (From Master, Overridden)
- [ ] Field override detection works for all field types
- [ ] Clear master resets form and removes indicators
- [ ] Manual entry mode works without master selection
- [ ] Backend stores service_type_master_id correctly
- [ ] Empty state shown when no masters available
- [ ] Error handling works for failed API calls
- [ ] Supported service types (hotel, flight, visa) show master selector
- [ ] Unsupported service types do not show master selector

## Related Documentation

- [Master Service Type Management - Admin](./MASTER-SERVICE-TYPE-MANAGEMENT.md)
- [Supplier Service Management Requirements](./SUPPLIER-SERVICE-MANAGEMENT-REQUIREMENTS.md)
- [Dynamic Service Form Component](./DYNAMIC-SERVICE-FORM.md)
