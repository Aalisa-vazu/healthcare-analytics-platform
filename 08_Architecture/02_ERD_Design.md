# Entity Relationship Design (ERD)

## Relationship 1

One Patient can have many Appointments.

One Appointment belongs to one Patient.

Relationship:

Patients (1) -------- (∞) Appointments

---

## Relationship 2

One Doctor can have many Appointments.

One Appointment belongs to one Doctor.

Relationship:

Doctors (1) -------- (∞) Appointments

## Relationship 3

One Department can have many Doctors.

One Doctor belongs to one Department.

Relationship:

Departments (1) -------- (∞) Doctors

## Relationship 4

One Appointment may lead to one Patient Visit.

One Patient Visit belongs to one Appointment.

Relationship:

Appointments (1) -------- (0 or 1) Patient_Visits