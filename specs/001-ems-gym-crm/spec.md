# Feature Specification: EMS Gym CRM System

**Feature Branch**: `001-ems-gym-crm`  
**Created**: 2025-09-26  
**Status**: Draft  
**Input**: User description: "Complete EMS Gym CRM system with multi-business support, automated salary calculation, digital session tracking, Excel integration, and business intelligence analytics"

## Execution Flow (main)
```
1. Parse user description from Input
   → ✅ Complete: Multi-business CRM with salary automation, session tracking, Excel integration
2. Extract key concepts from description
   → ✅ Actors: Business Owner, PTs, Staff, Customers
   → ✅ Actions: Manage customers, track sessions, calculate salaries, import data
   → ✅ Data: Customer records, PT packages, sessions, revenue, attendance
   → ✅ Constraints: Multi-tenant, Vietnamese language, Excel compatibility
3. For each unclear aspect:
   → ✅ All major aspects defined through extensive user consultation
4. Fill User Scenarios & Testing section
   → ✅ Complete: Primary workflows for all user types defined
5. Generate Functional Requirements
   → ✅ Complete: All requirements are testable and specific
6. Identify Key Entities (if data involved)
   → ✅ Complete: 8 core entities identified with relationships
7. Run Review Checklist
   → ✅ No [NEEDS CLARIFICATION] markers
   → ✅ No implementation details included
8. Return: SUCCESS (spec ready for planning)
```

---

## ⚡ Quick Guidelines
- ✅ Focus on WHAT users need and WHY
- ❌ Avoid HOW to implement (no tech stack, APIs, code structure)
- 👥 Written for business stakeholders, not developers

---

## User Scenarios & Testing

### Primary User Story
A Vietnamese business owner operating 5 different businesses (EMS gym, traditional gym, retail store, restaurant, kindergarten) needs to manage customer relationships, track PT sessions, and calculate staff salaries efficiently. The system replaces manual paper-based session tracking and 3-day Excel salary calculations with automated digital processes while maintaining compatibility with existing Vietnamese Excel workflows.

### Acceptance Scenarios

#### Customer Management
1. **Given** a new customer visits the EMS gym, **When** reception staff creates a customer profile with Vietnamese name and phone number, **Then** the system stores the customer data and generates a unique customer code
2. **Given** an existing customer from the gym also visits the restaurant, **When** staff searches by phone number, **Then** the system shows the existing customer profile and allows association with the restaurant business
3. **Given** a customer has incomplete contact information, **When** staff attempts to create the profile, **Then** the system validates required fields and shows Vietnamese error messages

#### PT Package Management  
1. **Given** a customer wants to purchase PT sessions, **When** staff creates a package for 100 sessions costing 100 million VND with 6-month duration, **Then** the system creates the package with expiration date and payment tracking
2. **Given** a customer pays 10 million VND as partial payment, **When** staff records the payment, **Then** the system unlocks 10 sessions and shows remaining balance of 90 million VND
3. **Given** a customer has used all their unlocked sessions, **When** they try to book another session, **Then** the system prevents booking and shows payment required message

#### Digital Session Tracking
1. **Given** a PT and customer are present for a session, **When** both verify the session via mobile device, **Then** the system records the session as completed and deducts one session from the customer's package
2. **Given** a customer cannot verify via mobile, **When** the system sends email verification, **Then** the customer receives a Vietnamese email with verification link
3. **Given** a session is scheduled but the customer doesn't show up, **When** the PT marks it as no-show, **Then** the system records the session but doesn't deduct from customer's package

#### Salary Calculation
1. **Given** it's the 4th of the month, **When** the owner runs salary calculation for all PTs, **Then** the system processes attendance data, session counts, and revenue attribution to generate complete salary reports in under 30 minutes
2. **Given** a PT generated 35 million VND revenue in a month, **When** salary calculation runs, **Then** the system applies 10% revenue bonus plus 50k VND per session according to tier rules
3. **Given** there are card payment processing fees, **When** calculating revenue bonuses, **Then** the system deducts 2% processing fees from card payments before bonus calculation

#### Excel Integration
1. **Given** the owner has a Vietnamese Excel file with revenue data, **When** they upload it to the system, **Then** the system maps Vietnamese column headers and imports all revenue records with validation
2. **Given** an Excel file has inconsistent date formats, **When** importing attendance data, **Then** the system processes various date formats and flags any unreadable entries
3. **Given** imported data contains duplicate entries, **When** processing the import, **Then** the system detects duplicates and allows user to choose skip, update, or error handling

### Edge Cases
- What happens when a customer's package expires but they have unused sessions?
- How does system handle PT schedule conflicts across multiple businesses?
- What occurs when Excel import fails mid-process with partial data loaded?
- How does system manage customer data when they become inactive for extended periods?
- What happens when multiple staff members try to verify the same session simultaneously?

## Requirements

### Functional Requirements

#### Multi-Business Management
- **FR-001**: System MUST support 5 business types (EMS gym, traditional gym, retail, restaurant, kindergarten) within single installation
- **FR-002**: System MUST isolate customer and financial data by business while allowing cross-business customer recognition
- **FR-003**: Business owner MUST be able to view consolidated reports across all businesses
- **FR-004**: Each business MUST have configurable settings for operating hours, package types, and pricing structures

#### User Management & Authentication
- **FR-005**: System MUST support role-based access with hierarchical permissions (Admin > Owner > Manager > PT > Staff)
- **FR-006**: Users MUST be able to access multiple businesses based on their assigned permissions
- **FR-007**: System MUST track user login sessions and provide audit trails for financial operations
- **FR-008**: System MUST support Vietnamese language interface for all user interactions

#### Customer Relationship Management
- **FR-009**: System MUST store comprehensive customer profiles including personal information, contact details, medical notes, and preferences
- **FR-010**: Customers MUST be uniquely identifiable across all businesses while maintaining business-specific data
- **FR-011**: System MUST track customer activity history including sessions, payments, and interactions
- **FR-012**: System MUST support customer segmentation and tagging for marketing purposes
- **FR-013**: System MUST calculate and display customer lifetime value and visit frequency metrics

#### PT Package System
- **FR-014**: System MUST support flexible package creation with configurable session counts, duration, and pricing
- **FR-015**: System MUST track partial payments and automatically unlock sessions based on payment ratio
- **FR-016**: System MUST prevent session booking when customer has no available sessions or expired packages
- **FR-017**: System MUST handle package extensions and session rollovers based on business policies
- **FR-018**: System MUST track which staff member sold each package for commission attribution

#### Digital Session Management
- **FR-019**: System MUST replace paper session sheets with digital verification requiring both PT and customer confirmation
- **FR-020**: System MUST support multiple verification methods including mobile app, email, and SMS
- **FR-021**: System MUST automatically deduct sessions from customer packages upon successful verification
- **FR-022**: System MUST handle session cancellations, no-shows, and rescheduling with appropriate business logic
- **FR-023**: System MUST track session completion rates and customer satisfaction ratings

#### Automated Salary Calculation
- **FR-024**: System MUST calculate PT salaries based on base salary, attendance days, session bonuses, and revenue bonuses
- **FR-025**: System MUST apply revenue tier bonuses (30M VND: 10% + 50k/session, 50M VND: 15% + 60k/session)
- **FR-026**: System MUST deduct processing fees (2%) from card payments before calculating revenue bonuses
- **FR-027**: System MUST generate payroll reports for bi-monthly payment schedule (4th and 11th of month)
- **FR-028**: System MUST produce salary calculation audit trails showing all components and calculations

#### Excel Integration & Data Import
- **FR-029**: System MUST import Vietnamese Excel files with column header mapping for revenue and attendance data
- **FR-030**: System MUST handle various date formats, number formats, and text encodings in imported files
- **FR-031**: System MUST validate imported data and provide detailed error reports for failed imports
- **FR-032**: System MUST export reports and data to Excel format compatible with Vietnamese accounting software
- **FR-033**: System MUST preserve all historical data during Excel migration and provide data comparison tools

#### Business Intelligence & Reporting
- **FR-034**: System MUST generate real-time dashboards showing business performance metrics
- **FR-035**: System MUST provide customer behavior analytics including visit patterns and spending trends
- **FR-036**: System MUST track PT performance metrics including revenue generation and customer satisfaction
- **FR-037**: System MUST identify high-value customers and provide recommendations for upselling opportunities
- **FR-038**: System MUST generate marketing insights and customer segmentation for targeted campaigns

#### Performance & Reliability
- **FR-039**: System MUST respond to common operations within 200 milliseconds
- **FR-040**: System MUST process Excel imports of 1000 rows within 30 seconds
- **FR-041**: System MUST support 100 concurrent users with graceful degradation up to 500 users
- **FR-042**: System MUST maintain 99.9% uptime with automatic backup and recovery procedures
- **FR-043**: System MUST provide mobile-responsive interface for all critical functions

### Key Entities

- **Business**: Represents each business location/type with settings, contact information, and operational parameters
- **User**: Staff members with roles, permissions, employment details, and salary information across multiple businesses
- **Customer**: Individual customers with personal information, preferences, medical notes, and cross-business relationship tracking
- **PT Package**: Service packages purchased by customers including sessions, payments, duration, and business rules
- **Session**: Individual training or service sessions with scheduling, verification, completion tracking, and customer feedback
- **Payment**: Financial transactions including amounts, methods, processing fees, and staff attribution
- **Revenue Record**: Imported and manual revenue entries with business attribution and bonus calculations
- **Attendance Record**: Staff attendance data used for salary calculations and operational reporting

## Review & Acceptance Checklist

### Content Quality
- [x] No implementation details (languages, frameworks, APIs)
- [x] Focused on user value and business needs
- [x] Written for non-technical stakeholders
- [x] All mandatory sections completed

### Requirement Completeness
- [x] No [NEEDS CLARIFICATION] markers remain
- [x] Requirements are testable and unambiguous  
- [x] Success criteria are measurable
- [x] Scope is clearly bounded
- [x] Dependencies and assumptions identified

## Execution Status

- [x] User description parsed
- [x] Key concepts extracted  
- [x] Ambiguities marked
- [x] User scenarios defined
- [x] Requirements generated
- [x] Entities identified
- [x] Review checklist passed