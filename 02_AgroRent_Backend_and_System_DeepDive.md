# Module 02: AgroRent — Backend & System Deep Dive

> [README Index](file:///c:/Users/Vinay%20Kumar/Desktop/HR%20Questions/README.md)

---

## 1. 45–60 Second Simple & Natural AgroRent Intro

### 🎯 Natural Pitch (Simple Words - Recommended for Interviews)
> "**AgroRent** is an online platform I built to help farmers rent agricultural equipment easily from nearby owners at affordable prices.
> 
> My partner worked on the React frontend, and **I handled the entire backend engineering using Node.js, Express, and MongoDB**.
> 
> My main job was to build secure REST APIs for login, equipment listings, and rental bookings. I implemented JWT for secure user sessions and bcrypt for password encryption. I also designed the MongoDB database schemas to link users, equipment, and bookings efficiently.
> 
> Overall, this project taught me how to structure backend code cleanly, handle API security, and manage database queries."

---

### Detailed / Formal Script (Alternative)
"One of my primary projects is **AgroRent**, a full-stack agricultural equipment rental platform designed to connect farmers with equipment owners to make high-grade farming tools accessible via transparent rentals.

We built the frontend using React with Vite and the backend using Node.js, Express.js, and MongoDB with Mongoose. **My primary contribution was owning the backend architecture, REST API design, database integration, authentication security, and deployment.**

On the backend, I designed RESTful endpoints for user authentication, product listings, equipment availability, and booking workflows. I implemented secure authentication using **JWT (JSON Web Tokens)** and password hashing with **bcrypt**, utilizing Express middleware for route protection and role-based authorization.

A major challenge I faced was structuring backend architecture for clean separation of concerns and handling concurrency during equipment booking. I solved this by strictly modularizing the code into Routes, Controllers, Middleware, and Mongoose Models, and thoroughly validating API responses using Postman.

I was also responsible for deployment, configuring environment variables, handling CORS policies, and deploying the backend to cloud services. This project gave me deep practical experience in API development, security protocols, database modeling, and server-side debugging."

---

## 2. Explicit Ownership Answer: "What exactly was YOUR contribution?"

### Script
"In this project, my team member focused on frontend UI components, while **I took complete ownership of the Backend Engineering and Deployment**:

1. **API Architecture**: Designed and implemented REST endpoints for `/api/auth`, `/api/equipment`, `/api/bookings`, `/api/users`, and `/api/notifications`.
2. **Authentication & Security**: Implemented JWT-based stateless session management, password salting/hashing using `bcryptjs`, and custom middleware for authentication and authorization.
3. **Database Engineering**: Modeled MongoDB schemas using Mongoose, established data relationships between Users, Equipment, and Bookings, and created index patterns for fast querying.
4. **Testing & Deployment**: Rigorously tested endpoints using Postman, wrote robust Express error-handling middleware, configured environment variables (`dotenv`), and managed backend deployment on Render/Vercel."

---

## 3. Deep Technical Cross-Examination & System Design Attack Questions (25+ Q&A)

### Section A: Authentication, Security & Data Protection

#### Q1: "You used JWT for authentication. Explain how a JWT works under the hood."
**Answer:**  
"A JSON Web Token (JWT) is an open standard (RFC 7519) for securely transmitting information between parties as a JSON object. It consists of three parts separated by dots (`.`):
1. **Header**: Contains token type (`JWT`) and signing algorithm (`HS256` or `RS256`). Base64Url encoded.
2. **Payload**: Contains claims (user data like `userId`, `role`, `exp` expiration timestamp). Base64Url encoded.
3. **Signature**: Created by taking the encoded header, encoded payload, a secret key stored on the server, and signing them with the algorithm specified in the header.

`Signature = HMACSHA256(base64UrlEncode(header) + "." + base64UrlEncode(payload), secret)`

When the client sends the token in the HTTP `Authorization: Bearer <token>` header, the backend verifies the signature using its secret key. If the signature matches, the payload is trusted without needing a database lookup for session data."

---

#### Q2: "Where did you store the JWT on the client side, and why? What are the security risks?"
**Answer:**  
"In our initial setup, tokens were stored in `localStorage` for simplicity. However, in production systems, storing tokens in `localStorage` makes them vulnerable to **XSS (Cross-Site Scripting)** attacks because malicious scripts can access `window.localStorage`.

The industry-standard approach—which I advocate for production—is storing JWTs in **HttpOnly, Secure, SameSite Cookies**:
- **HttpOnly**: Prevents client-side JavaScript from reading the cookie, mitigating XSS risks.
- **Secure**: Ensures the cookie is only transmitted over encrypted HTTPS connections.
- **SameSite=Strict/Lax**: Protects against **CSRF (Cross-Site Request Forgery)** attacks."

---

#### Q3: "JWT is stateless. How do you revoke a user's token immediately if their account is compromised or they log out?"
**Answer:**  
"Since JWTs are stateless, the server accepts any cryptographically valid token until it expires. To implement immediate revocation:
1. **Short Expiry + Refresh Tokens**: Issue access tokens with a very short life (e.g., 15 minutes) and refresh tokens stored in a database/Redis with a longer life (e.g., 7 days). When revoking, delete the refresh token from the database.
2. **Token Blacklisting (Redis)**: Maintain a blacklist in **Redis** storing revoked `jti` (JWT ID) tokens with a TTL (Time-To-Live) equal to the token's remaining lifespan. Middleware checks Redis before granting access.
3. **User Token Versioning**: Store a `tokenVersion` integer in the User schema in MongoDB. Include `tokenVersion` in the JWT payload. When a user logs out of all devices, increment `tokenVersion` in the DB. Middleware rejects tokens with outdated versions."

---

#### Q4: "Why use bcrypt for password storage? Why not SHA-256 or MD5?"
**Answer:**  
"Fast hash algorithms like SHA-256 or MD5 are designed for high throughput, making them vulnerable to **brute-force** and **rainbow table** attacks using modern GPUs (which can compute billions of SHA-256 hashes per second).

`bcrypt` is an adaptive key derivation function based on the Blowfish cipher:
- **Salt Generation**: Automatically attaches a unique random salt (e.g., 10-12 rounds) to every password, neutralizing rainbow table attacks.
- **Configurable Work Factor (Cost Factor)**: It is deliberately slow. A cost factor of 10-12 adds computational delay (e.g., ~100ms per attempt), making brute-force attacks computationally infeasible while remaining fast enough for single user login attempts."

---

### Section B: Database Modeling, Concurrency & Transactions

#### Q5: "How did you design the schema for equipment booking? How do you handle relationships in MongoDB?"
**Answer:**  
"We used Mongoose schema definitions:
- **User Schema**: `_id`, `name`, `email`, `passwordHash`, `role` (`owner`/`renter`).
- **Equipment Schema**: `_id`, `ownerId` (ObjectId ref User), `title`, `dailyRate`, `isAvailable`, `category`.
- **Booking Schema**: `_id`, `equipmentId` (ObjectId ref Equipment), `renterId` (ObjectId ref User), `startDate`, `endDate`, `totalPrice`, `status` (`pending`, `confirmed`, `cancelled`).

Relationships were established using Mongoose `ref` fields and queried using `.populate('equipmentId')` or aggregate pipelines when combining data."

---

#### Q6: "What happens if two farmers try to book the exact same equipment for overlapping dates at the exact same millisecond? How do you prevent double booking?"
**Answer:**  
"This is a classic **Race Condition** in concurrent backend systems.

To prevent double booking:
1. **Database Level Unique Index / Lock**: Use MongoDB ACID Transactions with **Optimistic Concurrency Control** (checking document version numbers) or **Pessimistic Locking**.
2. **Compound Index & Exists Check**: Create a compound index and execute atomic queries. In MongoDB, we use an atomic update query with date overlapping logic:

```javascript
const overlappingBooking = await Booking.findOne({
  equipmentId,
  status: { $ne: 'cancelled' },
  $or: [
    { startDate: { $lte: reqEndDate }, endDate: { $gte: reqStartDate } }
  ]
});
if (overlappingBooking) {
  return res.status(409).json({ message: "Equipment already booked for these dates." });
}
```
3. **Distributed Locks (Redis Mutex - Redlock)**: In a multi-server setup, acquire a distributed lock in Redis for `lock:equipment:<equipmentId>` for the duration of the booking transaction. If lock acquisition fails, return a busy response."

---

#### Q7: "Why did you choose MongoDB instead of PostgreSQL?"
**Answer:**  
"MongoDB was selected due to:
- **Document Flexibility**: Agricultural equipment listings have dynamic metadata (varying specifications for tractors, harvesters, irrigation pumps). JSON/BSON documents accommodate evolving schemas without complex DDL migrations.
- **Rapid Prototyping**: Seamless integration with Node.js/JavaScript (JSON natively mapped to JavaScript objects).

*Engineering Reflection*: If building for strict multi-table financial ledgers and complex transactional queries across 10+ relational entities, PostgreSQL with strong Foreign Keys and strict ACID compliance would be a superior choice."

---

### Section C: API Architecture & Scalability to 1 Million Users

#### Q8: "How would you scale AgroRent to handle 1 million active users?"
**Answer:**  
"To scale AgroRent to 1M users, I would implement a multi-tier horizontal scaling strategy:

```
[ Client Requests ]
        │
  [ Cloudflare CDN / WAF ]
        │
  [ Nginx Load Balancer ]
   ├── Server Instance 1 (Node.js)
   ├── Server Instance 2 (Node.js)
   └── Server Instance N (Node.js)
        │
  ┌─────┴─────────────────────────────┐
  │                                   │
[ Redis Cache ]               [ MongoDB Cluster ]
(Sessions, Rate Limits,     (Primary Replica Set +
 Equipment Availability)     Secondary Read Replicas)
```

1. **Stateless App Servers**: Keep Node.js instances completely stateless. Scale horizontally across container clusters (Docker + Kubernetes or AWS ECS) behind an **Nginx / AWS ALB** Load Balancer.
2. **Caching Tier (Redis)**: Cache high-frequency read operations (e.g., equipment listings, categories, user profiles) in Redis with appropriate TTL. This reduces database load by 80%+.
3. **Database Scaling**: Implement MongoDB **Replica Sets** (1 Primary for writes, multiple Secondaries for reads) and **Sharding** hashed on `ownerId` or `location`.
4. **Asynchronous Task Processing**: Offload heavy background tasks (email notifications, SMS alerts, invoice generation) to message queues like **RabbitMQ** or **Kafka** processed by background worker nodes."

---

#### Q9: "How would you design Rate Limiting to prevent API abuse or DDoS?"
**Answer:**  
"I would implement rate-limiting middleware using the **Token Bucket** or **Sliding Window Log** algorithm backed by Redis (`express-rate-limit` with `rate-limit-redis`).
- Limit: e.g., 100 requests per 15-minute window per IP address for standard APIs, and 5 requests per minute for sensitive endpoints like `/api/auth/login`.
- Headers returned: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`."

---

#### Q10: "What happens if a user's payment succeeds, but database update fails during booking?"
**Answer:**  
"This is an atomicity failure in distributed systems. To handle this:
1. **Webhooks over Synchronous Client Callbacks**: Never rely on client-side confirmation. The payment gateway (Stripe/Razorpay) calls a backend **Webhook** endpoint.
2. **Idempotency Key**: Process payment webhooks using an `event_id` or `idempotency-key` logged in DB. If gateway retries sending the webhook, check if `event_id` was already processed.
3. **Database Transaction**: Wrap the booking status update and payment record creation in a single session transaction (`session.startTransaction()`). If the DB update fails, trigger a payment refund via API."

---

## 4. Summary Matrix of Backend Technical Terminology

| Concept | What It Does in AgroRent | Why It Matters |
| :--- | :--- | :--- |
| **JWT** | Stateless authorization token | Avoids server-side session lookup |
| **bcrypt** | Adaptive salted password hashing | Protects credentials against rainbow tables |
| **Middleware** | Intercepts requests for authentication & schema validation | Modularizes cross-cutting concerns |
| **Postman** | Integration testing & API verification | Ensures payload correctness before frontend integration |
| **Mongoose ODM** | Data modeling and schema validation | Provides structured object mapping over document store |
