
## Pavithra's Module Contracts

### 1. Catalog Module

Responsibilities:
- Add and manage services.
- Retrieve available services.
- Retrieve service details.
- Manage counter eligibility.
- Provide available counter information.

### 2. Smart Queue Allocation

Responsibilities:
- Identify suitable counters.
- Check counter availability.
- Consider existing queue length.
- Allocate customers to suitable counters.
- Estimate waiting time.

### 3. Reporting Module

Responsibilities:
- Generate daily booking reports.
- Calculate average waiting time.
- Generate counter performance reports.
- Display queue statistics.

### Module Communication

- Catalog provides service information to Booking.
- Catalog provides counter eligibility information to Queue.
- Queue provides queue information to Reporting.
- Queue uses smart allocation logic developed by Pavithra.
