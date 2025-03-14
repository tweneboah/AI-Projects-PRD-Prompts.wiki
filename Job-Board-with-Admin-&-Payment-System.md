# Job Board with Admin & Payment System  

## Tech Stack  
- **Backend:** Express.js, MongoDB, Mongoose  
- **Frontend:** EJS, Tailwind CSS  
- **Authentication:** JWT (stored in cookies)  
- **Payment Gateway:** Paystack / Stripe  
- **Admin Management:** Admin panel for job approvals  

## Core Features  

### 1. User Authentication (JWT + Cookies)  
- Employers and job seekers must sign up and log in.  
- Authentication via JWT, stored in cookies for session management.  
- Admin accounts have special privileges.  

### 2. Job Posting (Paid Feature)  
- Employers must **pay a one-time fee** before posting a job.  
- Payment is handled through **Stripe**.  
- Once payment is successful, the job is **sent to admin for approval**.  

### 3. Admin Dashboard  
- Admin can **approve, reject, or delete** job listings.  
- Admin can **view payment transactions** and manage users.  
- Only **approved jobs** appear on the job board.  

### 4. Job Listings & Filtering  
- Jobs are displayed with filters:  
  - **Category:** IT, Marketing, Finance, etc.  
  - **Location:** Remote, City-based  
  - **Salary Range:** $1000-$2000, $2000-$5000, etc.  
- Pagination for easy browsing.  

### 5. Job Applications & Tracking  
- Job seekers can **apply for jobs** by submitting their **CV and cover letter**.  
- Employers can **view and manage applications** from their dashboard.  
- Job seekers can track their **application status** (Pending, Viewed, Rejected).  

### 6. Secure Payment System  
- Employers are required to **pay a one-time fee** before posting jobs.  
- Payment details are stored in MongoDB for admin reference.  
- Jobs remain **active for a limited period (e.g., 30 days)** after payment.  

### 7. User Dashboard  
- **Employers:** Can manage their job posts, view applications, and repost expired jobs.  
- **Job Seekers:** Can view applied jobs, update their profile, and save jobs for later.  

### 8. Logout & Security  
- JWT is stored in **httpOnly cookies** to prevent XSS attacks.  
- Automatic logout after inactivity.  

## How the Payment Works  
1. Employer clicks on **"Post a Job"**.  
2. They fill in job details and are redirected to the **payment page**.  
3. After payment, the job goes **to admin for approval**.  
4. Once approved, the job appears on the platform.  

## UI/UX Design
Your role is to focus on redesigning the existing pages to make it more intuitive, eye catchy, modern user-friendly, and make it responsive, without modifying the existing logics. Use ejs with tailwindcss and include icons
our brand colors. make it more colorful
Primary Colors:

##050b2c
##ffa509
#FFFFFF


 
