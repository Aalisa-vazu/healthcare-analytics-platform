# Healthcare Database Design

## Entity 1: Patients

The Patients table stores the demographic and contact information for every patient registered in the hospital.

### Attributes

- PatientID (Primary Key)
- FirstName
- LastName
- DateOfBirth
- Gender
- PhoneNumber
- Email
- Address
- RegistrationDate
- Status
- InsuranceStatus
- InsuranceProvider
- InsurancePolicyNumber
- EmergencyContactName
- EmergencyContactPhone
- BloodGroup
- Allergies
- MedicalHistory

## Entity 2: Doctors

The Doctors table stores information about every doctor working in the hospital.

### Attributes

- DoctorID (Primary Key)
- FirstName
- LastName
- DepartmentID
- Specialty
- PhoneNumber
- Email
- YearsOfExperience
- LicenseNumber
- EmploymentStatus

## Entity 3: Departments

The Departments table stores information about each department within the hospital.

### Attributes

- DepartmentID (Primary Key)
- DepartmentName
- DepartmentLocation
- DepartmentPhone
- HeadDoctorID
- Status

## Entity 4: Medicines

The Medicines table stores information about medicines available in the hospital pharmacy.

### Attributes

- MedicineID (Primary Key)
- MedicineName
- BrandName
- GenericName
- Dosage
- MedicineType
- UnitPrice
- Manufacturer
- ManufacturingDate
- ExpiryDate
- StockQuantity
- PrescriptionRequired
- Status

## Entity 5: Insurance_Providers

The Insurance_Providers table stores information about insurance companies that work with the hospital.

### Attributes

- InsuranceProviderID (Primary Key)
- ProviderName
- ProviderType
- ContactNumber
- Email
- Address
- Website
- Status