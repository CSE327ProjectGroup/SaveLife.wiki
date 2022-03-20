# Use Case Name: Register 

**Actor(s):** Patient, Donor, Volunteer

**Description:** 
1. Input a valid mail address.
2. Check the mail address if any account has already 
 been created with it earlier.
3. Input all required information.
4. Input a strong password and choose an identity as 
either Donor, Patient, or Volunteer.
5. Store new user accounts into the database.
6. Verify the user account.

**Exception:**
1. Required page not found.
2. No database connection.

**Precondition:**
1. URL of the ‘Registration’ hyperlink page.

**Post-condition:**
1. Successful – Create user successfully.
2. Unsuccessful – Stay on the same page, show 
correction message if the user gives incorrect 
inputs, otherwise don’t show failure message.
3. Exception – Stay on the same page if possible.

# Use Case Name: Login

**Actor(s):** Patient, Donor, Volunteer

**Description:** 
1. Input valid Username and Password.
2. Check Username and password (Authentication).
3. Save username and password for future login.
4. Change the password by verifying the account in case the password is forgotten. 

**Exception:**
1. Required page not found.
2. No database connection.

**Precondition:**
1. URL of ‘Login’ hyperlink page.

**Post-condition:**
1. Successful –Login successfully.
2. Unsuccessful   –   Stay on the same page,   show
correction message if the user gives incorrect
inputs, otherwise don’t show failure message.
3. Exception – Stay on the same page if possible.

# Use Case Name: Donate

**Actor(s):** Donor

**Description:**
1.	Select the Donate button.
2.	Choose between four options, “Live Donation”, “After Death Donation”, “Money Donation”, "View Patient List".
3. Select "View patient list" to view the details of patients who need organs.
4.	Input all required information in case of “Live Donation” and “After Death Donation”
5.	Check all information and verify.
6.	Store all information in the database.
7.	Redirect to the payment gateway in case of money donation.
8.	Choose any payment options from “Bank Transfer”, “Card payment”, “Mobile Banking”, “Cash”.
9.	Check Payment related info and verify.


**Exception:**
1.	Runtime Error.
2.	Required page not found.
3.	No database Connection.
4.	Payment gateway error.

** PreCondition:**
1.	Log in to the system.
2.	URL of “Live Donation”, “After Death Donation”, and “Money Donation” hyperlink pages
3.	Internet Connectivity.

**PostCondition:**
1.	Successful: Donation information stored successfully / Money Donation is successful 
2.	Unsuccessful: Stay on the same page showing an error message.
3.	Exception: Stay on the same page if possible.

# Use Case Name: Live Chatting

**Actor(s):** Donor, Patient, Volunteer, Admin 

**Description:**
1.	Select Live Chat Button.
2.	Write a message in the chatbox.
3.	System will send an instant automated reply.
4.	System will assign a representative to chat with within 30 minutes.

**Exception:**
1.	Runtime Error.
2.	Required page not found.

**PreCondition:**
1.	Log in to the system.
2.	Internet Connectivity.

**PostCondition:**
1.	Successful: Chatting with one of the representatives successfully. 
2.	Unsuccessful: Stay on the same page showing an error message.
3.	Exception: Stay on the same page if possible.

# Use Case Name: Search

**Actor(s):** Patient

**Description:**
1. Select the search button.
2. Enter keywords to search for the required organ.
3. System will show the details of the organ if found.
4. System will show a "No result Found" message if not found.

**Exception:**
1. Required page not found.
2. No database connection.
3. URL of the ‘Search’ hyperlink page.

**Precondition:**
1. User role has to be ‘Patient’.
2. Users must be logged in.

**Postcondition:**
1. Successful: User finds details of the required organ.
2. Unsuccessful: Stay on the same page, show the "No results found" message.
3. Exception: Stay on the same page, show the "Wrong keyword" message.


# Use Case Name: Volunteering

**Actor(s):** Volunteer

**Description:**
1. Choose any of the available volunteering activities.
2. Check notifications of volunteering activities nearby
4. Accept requests for volunteering activities.

**Exception:**
1. Runtime Error.
2. No database connection.

**Precondition:**
1. User role has to be ‘Volunteer’.
2. Users must be logged in.
3. Stable Internet Connection.

**Postcondition:**
1. Successful: User volunteers successfully.
2. Unsuccessful: Stay on the same page, Don't create any error message.
3. Exception: Stay on the same page if possible.

# Use Case Name: Request for Organ

**Actor(s):**      Patient 

**Description:**
1. Make a request for an unavailable organ.
2. Give required health information to proceed.

**Exception:**
1. Required page not found.
2. No database connection.

**Precondition:**
1. Must login to the system.
2. User role has to be ‘Patient’.
3. URL of ‘Request for Organ’ hyperlink page.

**Post-condition:**
1. Successful – Proceed user request successfully.
2. Unsuccessful – Stay on the same page, show 
correction message if the user has given incorrect 
inputs, otherwise don’t show failure message.
3. Exception – Stay on the same page if possible.

# Use Case Name: Transplantation Centers

**Actor(s):** Patient, Donor

**Description:** 
1. Get information about Hospitals & Doctors.

**Exception:**
1. Required page not found.
2. No database connection.

**Precondition:**
1. Must login to the system.
2. User role has to be ‘Patient’ & ‘Donor’.
3. Stable Internet Connection.

**Post-condition:**
1. Successful – Hospitals & Doctors details shown 
successfully.
2. Unsuccessful – Stay on the same page
3. Exception – Stay on the same page if possible.

# Use case Name: Fundraising 

**Actor(s):** patient 

**Description:**
 
1. Upload valid documents, treatment expense records, bank 
statements. 
2. Check all the uploaded information and verify.
3. Store all the information in the database. 
4. Request for fundraising after providing all required information. 

**Exception:** 
1. Required page not found.
2. File format unsupported.
3. Runtime Error.
4. Invalid information.

**Pre-condition:** 
1. Log into the system.
2. URL of “Fundraising” hyperlink page.
3. Internet connectivity.

**Post-condition:** 
1. Successful: Fundraising request successfully submitted.
2. Unsuccessful: Stay on the same page, “Invalid information” showing 
failure message.
3. Exception: Stay on the same page if possible

# Use case Name: payment

**Actor(s):** Patient, Donor, Volunteer.

**Description:**
 
1. Select the payment option among Bank transfer, mobile banking, 
card payment, and cash. 
2. Provide the valid bank account details(bank transfer), mobile 
banking details(mobile banking), visa or credit card details(card 
payment), address(if cash).
3. Provide the correct OTP code(mobile banking) and security 
code(card payment).
4. Provide the patient ID. 
5. Check all the details information and verify.
6. Store all the information in the database.

**Exception:**
1. Required page not found.
2. Payment gateway error.
3. Running time error.
4. Invalid Information.

**Pre-condition:** 
1. Log into the system.
2. URL of “Payment” hyperlink page.
3. Internet connectivity.

**Post-condition:** 
1. Successful:  Successfully payment done.
2. Unsuccessful: Stay on the same page, “payment Unsuccessful”   
showing failure message. 
3. Exception: Stay on the same page if possible.