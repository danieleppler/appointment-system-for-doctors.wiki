## appointment system for doctors

# Intro
Appointment management system for patients and doctors. I used android studio IDE and wrote the code in Java PL.
For saving the data I used Google Firebase DB. I also used firebase authentication for the SignUp/Login process.
The application offers the following features for the use of doctors and patients : 
**Patients **-  1. View a list of doctors, filter it by if the doctor is available right now.
                2. Book an appointment with a doctor, if the doctor is available, the patient will get a notification.
                3. If the doctor is not available, the patient will enter a waiting list for the doctor.
                4. Show all the doctors that the patient is on the waiting list for their appointment. see what is his place in every list. 
                5. Cancel a place on a waiting list.
**Doctors** - 1. View the current appointment
              2. View the waiting list ordered by arrival time to the clinic.

## About the DB
The application runs on a shared database and listens to real-time changes. I basically chose to work with Firebase because of the dynamic way you
can save data. The DB is constructed by 3 big real-time databases.
The DB is filled with some test data so you won't need to signup a couple of real patients ( real emails required) 
existing patient details log in - username: p111111111, password: 111111111, email : Danieleppler51@gmail.com
existing doctor details log in - username: i111111111, password: 111111111, email : doctesttask@gmail.com
 Link to view the interior of the DB: https://console.firebase.google.com/u/0/project/appointment-system-for-doctors/database/appointment-system-for-doctors-default-rtdb/data

## Packages API
**data object** - handling all the data objects for invoking data/inserting data to the DB (especially in signup).Client - data object that holds all the relevant data mutual to doctor and patient, like name, age, etc... ClientDoctors - holds all the relevant data for doctors, inherit, and Similarly ClientPatients. 
**Entry/FireBase** handling the signup/login issues, and other features like locking the account after 3 wrong passwords are inserted, and the "I forget my password" process.
**Comparators** 2 Comparators to show relevant data on the waiting lists (comparator by place in the list for patient view, and comparator by arrival time to the clinic for doctor view).

## Activities
**Patient_Main** - the main screen of the patient. from here he can see the list of doctors, make an appointment. On the screen, there is a button that connects to the Patient_Appointments 
**Patient_Appointments ** - here the patient sees all the appointments he waits on the waiting list and his place on each one of them.
**Doctor_Main** - the main screen of the doctor. from here he can see the current appointment and see the waiting list as well. notice that in the code I initialized final element _APP_TIME which defines how much time each appointment will take.

## Points of improvement 
1. Minimizing the sign-up view, can dedicate one screen to the mutual details of patient and doctor and then split the views.
2. Changing the listview to recycler view, I learned too late that is more convenient to use and has more design options.
3. some Show_Wl(show the waiting list) and forWard_WL(update the waiting list) can be used same to doctors and patients, I couldn't figure out how in the restricted time because when I tried to define the function as static the asynchronous way that the function that invokes data from the DB works I got wrong results. 






