# AroPaws API Reference

## Authentication Endpoints

### POST /auth/register
Register new user with phone number verification.

**Request Body:**
{
"phone": "+919876543210",
"user_type": "pet_owner|service_provider|veterinarian",
"language": "en|hi"
}


**Response:**
{
"success": true,
"message": "OTP sent successfully",
"session_id": "uuid-string"
}


### POST /auth/verify-otp
Verify OTP and complete registration.

**Request Body:**
{
"session_id": "uuid-string",
"otp": "123456",
"profile_data": {
"name": "User Name",
"email": "[user@example.com](mailto:user@example.com)",
"address": "User Address"
}
}


## Pet Management Endpoints

### POST /pets
Create new pet profile.

**Headers:**
Authorization: Bearer <jwt_token>
Content-Type: application/json


**Request Body:**
{
"name": "Pet Name",
"species": "dog|cat|bird|other",
"breed": "Breed Name",
"age": 3,
"gender": "male|female",
"weight": 15.5,
"medical_info": {
"vaccinations": [],
"allergies": [],
"conditions": []
}
}


### GET /pets/{pet_id}/medical-records
Retrieve pet medical records with proper authorization.

**Response:**
{
"pet_id": "uuid",
"records": [
{
"id": "uuid",
"date": "2024-01-15",
"type": "vaccination|consultation|treatment",
"provider": "Dr. Smith",
"diagnosis": "Routine checkup",
"treatment": "Vaccination administered",
"prescriptions": [],
"attachments": []
}
]
}


## Service Discovery Endpoints

### GET /services/search
Search for services based on location and filters.

**Query Parameters:**
- `lat`: Latitude coordinate
- `lng`: Longitude coordinate  
- `radius`: Search radius in kilometers (max 15)
- `service_type`: Service category filter
- `price_min`: Minimum price filter
- `price_max`: Maximum price filter
- `rating_min`: Minimum rating filter

**Response:**
{
"providers": [
{
"id": "uuid",
"name": "Provider Name",
"services": ["grooming", "walking"],
"rating": 4.8,
"reviews_count": 156,
"distance": 2.3,
"availability": "available|busy|offline"
}
],
"total": 25,
"page": 1
}


## Booking Management Endpoints

### POST /bookings
Create new service booking.

**Request Body:**
{
"provider_id": "uuid",
"pet_id": "uuid",
"service_type": "grooming",
"date": "2024-01-20",
"time_slot": "10:00-11:00",
"special_instructions": "Pet is nervous around strangers",
"total_amount": 1500
}


### PATCH /bookings/{booking_id}/status
Update booking status (provider only).

**Request Body:**
{
"status": "accepted|declined|in_progress|completed|cancelled",
"notes": "Optional status update notes"
}


## Payment Endpoints

### POST /payments/create-order
Create Razorpay order for booking payment.

**Request Body:**
{
"booking_id": "uuid",
"amount": 1500,
"currency": "INR",
"payment_method": "upi|card|wallet"
}


### POST /payments/verify
Verify payment completion and update booking.

**Request Body:**
{
"razorpay_payment_id": "pay_xxxxx",
"razorpay_order_id": "order_xxxxx",
"razorpay_signature": "signature_xxxxx",
"booking_id": "uuid"
}


## Error Handling

All API endpoints return consistent error responses:

{
"error": true,
"message": "Human readable error message",
"code": "ERROR_CODE",
"details": {
"field": "validation error details"
}
}


## Rate Limiting
- General endpoints: 100 requests per minute per user
- Authentication endpoints: 5 requests per minute per IP
- File upload endpoints: 10 requests per minute per user
- Payment endpoints: 20 requests per minute per user