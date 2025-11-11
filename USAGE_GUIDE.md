# LibraryMate Usage Guide

## Table of Contents
1. [Getting Started](#getting-started)
2. [Student Management](#student-management)
3. [Book Management](#book-management)
4. [Book Issuance](#book-issuance)
5. [Book Returns](#book-returns)
6. [Overdue Management](#overdue-management)
7. [Fine Calculation](#fine-calculation)
8. [SMS Alerts](#sms-alerts)
9. [Reports](#reports)

## Getting Started

### Accessing the System

1. Open your web browser
2. Navigate to: `http://localhost:8080/LibraryMate`
3. You'll see the LibraryMate dashboard

### Dashboard Overview

The dashboard provides quick access to:
- Book Management
- Student Records
- Issue Books
- Return Books
- Overdue Books
- Fine Management

## Student Management

### Adding a New Student

1. Click on "Students" in the navigation menu
2. Click the "+ Add New Student" button
3. Fill in the student details:
   - Student ID (unique identifier)
   - Full Name
   - Email Address
   - Phone Number (format: +91XXXXXXXXXX)
   - Department
   - Course (e.g., B.Tech, MBA, B.Sc)
   - Semester (1-8)
4. Click "Add Student"

### Viewing Student Details

1. Go to Students page
2. Click "View" button next to any student
3. See complete student information and borrowing history

### Updating Student Information

1. View student details
2. Click "Edit" button
3. Update required fields
4. Click "Update Student"

### Deactivating a Student

1. View student details
2. Click "Deactivate" button
3. Confirm the action
4. Student will no longer be able to borrow books

## Book Management

### Adding a New Book

1. Click on "Books" in the navigation menu
2. Click "+ Add New Book" button
3. Fill in book details:
   - Book ID (unique identifier)
   - Title
   - Author
   - ISBN
   - Category (Marketing/Accountancy/Science/Fiction)
   - Publisher
   - Total Copies
4. Click "Add Book"

### Book Categories

LibraryMate organizes books into four main categories:

1. **Marketing**: Business, Marketing, Sales books
2. **Accountancy**: Finance, Accounting, Taxation books
3. **Science**: Physics, Chemistry, Biology, Mathematics books
4. **Fiction**: Novels, Short stories, Literature

### Filtering Books by Category

1. Go to Books page
2. Use the "Filter by Category" dropdown
3. Select desired category
4. View filtered results

### Updating Book Information

1. View book details
2. Click "Edit" button
3. Update required fields
4. Click "Update Book"

### Managing Book Copies

- **Total Copies**: Total number of copies owned
- **Available Copies**: Copies currently available for issuance
- System automatically updates available copies on issue/return

## Book Issuance

### Issuing a Book to Student

1. Click "Issue Book" in navigation
2. Enter Student ID
3. Enter Book ID
4. Click "Issue Book"

### Issuance Rules

- Maximum 3 books per student
- Issue period: 14 days
- Book must be available (availableCopies > 0)
- Student must be active

### Issuance Confirmation

After successful issuance, you'll see:
- Issuance ID
- Issue Date
- Due Date
- Student and Book details

## Book Returns

### Processing a Book Return

1. Click "Return Book" in navigation
2. Enter Issuance ID
3. Click "Return Book"
4. System calculates any applicable fines

### Return Scenarios

#### On-Time Return
- No fine charged
- Book status: RETURNED
- Available copies increased by 1

#### Late Return
- Fine calculated automatically
- Fine: ₹10 per day overdue
- Maximum fine: ₹500
- Book status: OVERDUE
- Student must pay fine

### Viewing Active Issuances

The Return Book page shows all active issuances with:
- Issuance ID
- Student ID
- Book ID
- Issue Date
- Due Date
- Days Remaining

## Overdue Management

### Viewing Overdue Books

1. Click "Overdue" in navigation
2. See list of all overdue books with:
   - Student details
   - Book details
   - Days overdue
   - Fine amount

### Overdue Statistics

Dashboard shows:
- Total overdue books
- Total fines accumulated
- Average days overdue

### Sending SMS Reminders

1. Go to Overdue page
2. Click "📱 Send SMS Reminders" button
3. System sends SMS to all students with overdue books
4. Confirmation message displayed

## Fine Calculation

### Fine Structure

- **Daily Fine**: ₹10 per day after due date
- **Maximum Fine**: ₹500 per book
- **Grace Period**: None (fine starts from day 1 after due date)

### Fine Calculation Formula

```
Days Overdue = Current Date - Due Date
Fine Amount = Days Overdue × ₹10
Final Fine = min(Fine Amount, ₹500)
```

### Examples

| Days Overdue | Calculated Fine | Actual Fine |
|--------------|----------------|-------------|
| 1 day        | ₹10            | ₹10         |
| 5 days       | ₹50            | ₹50         |
| 30 days      | ₹300           | ₹300        |
| 60 days      | ₹600           | ₹500 (max)  |

### Fine Payment

1. Student returns book
2. System calculates fine
3. Librarian collects fine
4. Mark fine as paid in system
5. Update book status to RETURNED

## SMS Alerts

### Automated SMS Features

LibraryMate sends automated SMS alerts for:

1. **Book Issuance Confirmation**
   - Sent immediately after book is issued
   - Contains: Book title, Due date

2. **Due Date Reminder**
   - Sent 1 day before due date
   - Contains: Book title, Due date

3. **Overdue Notification**
   - Sent daily for overdue books
   - Contains: Book title, Days overdue, Fine amount

### SMS Configuration

SMS alerts require Twilio account setup:

1. Sign up at https://www.twilio.com/
2. Get Account SID and Auth Token
3. Update `config/sms.properties`
4. Enable SMS: `sms.enabled=true`

### SMS Format Examples

**Issuance Confirmation:**
```
Dear John Doe, Book 'Marketing Management' issued successfully. 
Due date: 15-Nov-2024. -LibraryMate
```

**Overdue Alert:**
```
Dear John Doe, Book 'Marketing Management' is overdue. 
Fine: ₹120. Please return immediately. -LibraryMate
```

## Reports

### Available Reports

1. **Book Inventory Report**
   - Total books by category
   - Available vs Issued books
   - Most borrowed books

2. **Student Activity Report**
   - Active students
   - Books per student
   - Students with overdue books

3. **Fine Collection Report**
   - Total fines collected
   - Pending fines
   - Fine collection by period

4. **Issuance Statistics**
   - Daily/Monthly issuance trends
   - Popular categories
   - Return rate statistics

### Generating Reports

Reports can be generated using MongoDB queries (see DATABASE_SCHEMA.md)

## Best Practices

### For Librarians

1. **Daily Tasks**
   - Check overdue books
   - Send SMS reminders
   - Process returns and collect fines
   - Update book availability

2. **Weekly Tasks**
   - Review inventory
   - Generate activity reports
   - Check for damaged books
   - Update student records

3. **Monthly Tasks**
   - Generate comprehensive reports
   - Review fine collection
   - Plan book acquisitions
   - Database backup

### For Students

1. **Borrowing Books**
   - Check book availability before visiting
   - Carry student ID card
   - Note the due date
   - Maximum 3 books at a time

2. **Returning Books**
   - Return before due date to avoid fines
   - Check book condition
   - Get return confirmation
   - Pay any applicable fines

3. **Avoiding Fines**
   - Set reminders for due dates
   - Return books on time
   - Renew if needed (contact librarian)
   - Keep phone number updated for SMS alerts

## Troubleshooting

### Common Issues

**Issue: Cannot issue book**
- Check if student has reached maximum limit (3 books)
- Verify book is available
- Ensure student is active

**Issue: SMS not received**
- Verify phone number format (+91XXXXXXXXXX)
- Check SMS configuration
- Ensure Twilio account has balance

**Issue: Fine calculation incorrect**
- Verify system date/time is correct
- Check due date in database
- Recalculate manually if needed

## Support

For technical issues or questions:
- Contact system administrator
- Check DEPLOYMENT.md for technical details
- Review DATABASE_SCHEMA.md for data queries

## System Maintenance

### Regular Maintenance

1. **Database Backup**: Daily automated backup
2. **Log Review**: Weekly log file review
3. **Performance Check**: Monthly performance audit
4. **Security Update**: Regular security patches

### Data Cleanup

1. Archive old issuance records (older than 1 year)
2. Remove inactive students (after graduation)
3. Update book inventory
4. Clean up temporary files

## Future Enhancements

Planned features for future versions:
- Book reservation system
- Online catalog search
- Email notifications
- Mobile app
- Barcode scanning
- Digital library integration
- Advanced analytics dashboard
