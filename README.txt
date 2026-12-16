HOSPITAL MANAGEMENT SYSTEM WEBSITE

RUN THE WEBSITE
1. Extract this ZIP file.
2. Open the Hospital_Management_Website folder.
3. Double-click index.html.
4. It opens in Chrome, Edge, or another modern browser.

MODULES
- Dashboard
- Hospital Management: create, list, search and delete hospitals
- Doctor Management: create, list, search and delete doctors
- Patient Management: create, list, search and delete patients
- Appointment Management: book, list, search and delete appointments

The initial sample records follow the hospital, doctor, patient and appointment
records in the supplied C program. New entries are stored in this browser using
localStorage, so they remain after refreshing the page in the same browser.

IMPORTANT BACKEND NOTE
This ZIP contains the frontend website. It is not yet connected to the C console
program. A browser cannot directly run a scanf/printf console program. To connect
the two, the C program must be adapted to provide HTTP/API endpoints, and the
frontend JavaScript must call those endpoints using fetch().
