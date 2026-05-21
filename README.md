# Loan-Approval-Automation-System-Using-Entry-Level-Salesforce-Admin-
Built a Loan Approval System using Salesforce Admin tools to automate loan application tracking, approval workflows, customer record management, and reporting.
# Simple Loan Approval Tracker

Beginner Salesforce Admin project for tracking loan requests and using basic automation to update the loan status.

## Project Goal

Create a simple Salesforce app where a user can enter a loan request, check whether the applicant meets basic requirements, and view loan records in reports.

This project is intentionally beginner-friendly. It uses only:

- One custom object
- A few custom fields
- Basic validation rules
- One simple record-triggered Flow
- Basic reports and one dashboard

## Business Scenario

A small lending team wants to track loan applications in Salesforce instead of using spreadsheets. The team needs to know who applied, how much they requested, their credit score, and whether the loan is approved, rejected, or still under review.

## Main Features

- Custom `Loan Application` object
- Basic fields for applicant name, loan amount, income, and credit score
- Simple Flow that updates the status based on credit score
- Validation rules to prevent bad data
- Reports showing approved, rejected, and pending applications
- Sample records for testing

## Project Files

- `docs/project-overview.md`: simple project explanation
- `docs/data-model.md`: object and field setup
- `docs/automation-design.md`: beginner Flow setup
- `docs/validation-rules.md`: simple validation rules
- `docs/reports-dashboard.md`: basic report and dashboard ideas
- `docs/testing-guide.md`: beginner test cases
- `docs/salesforce-build-checklist.md`: step-by-step build checklist
- `docs/demo-and-resume-notes.md`: demo script and resume bullets
- `data/sample-loan-applications.csv`: sample data

## Build Order

1. Create the `Loan Application` custom object.
2. Create the fields from `docs/data-model.md`.
3. Add the validation rules from `docs/validation-rules.md`.
4. Build the simple Flow from `docs/automation-design.md`.
5. Create the reports and dashboard from `docs/reports-dashboard.md`.
6. Test the project using `docs/testing-guide.md`.

## What This Project Shows

This project shows that I understand beginner Salesforce Admin skills:

- Creating a custom object
- Creating fields
- Using picklists
- Writing simple validation rules
- Building a basic Flow
- Creating reports and dashboards
- Testing a simple business process
