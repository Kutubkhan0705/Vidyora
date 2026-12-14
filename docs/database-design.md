
# Vidyora – Database Design

## 1. Schools Collection
- _id
- schoolName
- schoolCode
- email
- phone
- address
- logo
- status
- createdAt

## 2. Users Collection
- _id
- schoolId (null for platform super admin)
- name
- email
- mobile
- passwordHash
- role
- isActive
- createdAt

## 3. Students Collection
- _id
- schoolId
- admissionNumber
- name
- dateOfBirth
- gender
- classId
- parentUserIds
- address
- admissionDate
- status

## 4. Teachers Collection
- _id
- schoolId
- userId
- employeeId
- qualification
- assignedClassIds

## 5. Classes Collection
- _id
- schoolId
- className
- section
- classTeacherId
- academicYear

## 6. Fee Structures Collection
- _id
- schoolId
- classId
- academicYear
- monthlyTuitionFee
- dueDay
- status

## 7. Fee Invoices Collection
- _id
- schoolId
- studentId
- invoiceNumber
- academicYear
- billingPeriod
- feeItems
- totalAmount
- paidAmount
- balanceAmount
- dueDate
- status
- createdAt

### Fee Item Fields
- feeType
- description
- amount
- paidAmount
- balanceAmount

## 8. Payments Collection
- _id
- schoolId
- studentId
- invoiceId
- amount
- paymentMode
- transactionId
- gatewayOrderId
- gatewayPaymentId
- status
- paidAt

## 9. Receipts Collection
- _id
- schoolId
- studentId
- paymentId
- receiptNumber
- receiptDate
- pdfUrl

## 10. Notices Collection
- _id
- schoolId
- title
- description
- targetAudience
- createdAt

## Important Rules
- Every school-specific document must contain schoolId.
- Student records must be isolated by school.
- Every payment must be verified on the backend.
- Receipts must be linked to verified payments.
- Fee invoices must preserve their original fee descriptions.
- Financial records must not be silently overwritten.