# Table of Contents

* [TODO List](https://github.com/PredigSystem/PredigApp/wiki/First-Sprint#todo-list)
   * [Requirements document](https://github.com/PredigSystem/PredigApp/wiki/First-Sprint#requirements-document)
   * [Prototype](https://github.com/PredigSystem/PredigApp/wiki/First-Sprint#prototype)
* [Sprint Planning Meeting](https://github.com/PredigSystem/PredigApp/wiki/First-Sprint#sprint-planning-meeting)
* [Sprint Daily Meetings](https://github.com/PredigSystem/PredigApp/wiki/First-Sprint#sprint-daily-meetings)
* [Sprint Review and Retrospective Meetings](https://github.com/PredigSystem/PredigApp/wiki/First-Sprint#sprint-review-and-retrospective-meetings)
* [Data Model](https://github.com/PredigSystem/PredigApp/wiki/First-Sprint#data-model)
* [WebApp](https://github.com/PredigSystem/PredigApp/wiki/First-Sprint#webapp)

# TODO List:
## Requirements document

* Requirements
* Main use cases
* General architecture
* Data model
* Product backlog
* Sprint backlog tasks + dedication time to each one (an estimation)
* Main screens design mockup
* Navigation schema between activities

Full document [here](https://drive.google.com/file/d/11Vu-Rj1bQWY_hWePEG3bm4dAHVU7ce_7/view?usp=sharing).

## Prototype
1. Basic App navigation
2. Layout design

#  Sprint Planning Meeting

* Project Leader: Pau Balaguer

Every Monday there is a team meeting. There, we discuss all the work done and the pending one. The first meetings were focused on the focus group session. After that, all the discussed topics were concluded by developing a hand drawn prototype.
The most important things for this Sprint are:
* **Login layout:** Users will be able to log in by email/password mode. The registration of new users must be done by the doctor in the [WebApp](https://predigsystem-webapp.herokuapp.com/login.html).
* **Home layout:** Will be a very simple layout with a big button. This button will redirect the patient to a Bluetooth connection layout. Once the device is connected. The Results Layout will be shown.
* **Map layout:** A map with the nearest pharmacies and hospitals will be available for all the patients.
* **Dashboard layout:** Some charts with the historical data will be available for all the patients.
* **Calendar layout:** Patients will be able to see the next doctor's visits in the Calendar layout.
* **FAQ layout:** Frequently Asked Questions for the patients with the blood pressure not normal.
* **Settings layout:** Settings for the users customization.

There are some aspects that we have to take into account:
* Most of the patients will be old-persons so the app must be as simple as posible.
* Users should be able to customize his notifications.
* Doctor can contact with the patient but the patient cannot.
* The data storage must be secure and efficient (network connection should be checked before). 

The team members decided to divide the work following:
* Each team component choose one issue to be done during the next days. Every finished issue is pushed to master branch and discussed with the other team members.
* All the members must know all the changes and how the code works everywhere.
* System architecture (and also the layouts organization) can be changed if the rest of the members are agree.

#  Sprint Daily Meetings

## 16/10 17/10 and 18/10

* Focus group needs to be prepared.
* It's very important to decide the correct topics to be discussed to get more information.
* Every member of the group will present some topics. The most interesting will be exposed.
* Slides presentation is also needed.

## 23/10 24/10 and 25/10

* The focus group it's already done.
* Lots of ideas and features appeared.
* The conclusion and analysis report needs to be done.
* A first hand drawn prototype is done. The application structure now is more clear.
* The Github project is created and we start to develop the first layouts.
* Requirements document is needed.
* Architecture of the application:
![alt text](https://www.dropbox.com/s/cn1k5to414uczl4/Architecture.png?raw=1)

## 30/10 and 31/10

* All the requirements were decided.
* The first sprint planning was defined and divided into different tasks.
* The first layouts are finished and the Requirements document is structured.
* The tasks estimation time is defined.
* The tasks are divided according to its estimation time.

#  Sprint Review and Retrospective Meetings

* The workflow is good.
* Documentation is already done.
* All the project code and operations must be known for all the team members. If one of the members decide to use an specific library or whatever, other members should be notified.
* WebApp prototype is an extra work but it is fine.
* The next sprint goals must be decided as soon as possible. We have to think about how to get a device and how will the server database be.
* If server database is not available, an internal database storage can be used.
* The Project Leader has to change.

# Data Model
![alt text](https://www.dropbox.com/s/ldmdypgt7d9vxcu/DataModel.png?raw=1)

## User

* nif: String (Primary Key)
* name: String
* phone: Number
* adress: String
* createdAt: Date

## Role

Possible options:
* DOCTOR
* PATIENT
* ADMIN

## BloodPressure

* systolic: Double
* diastolic: Double
* date: Date
* position: String

## VisitDoctor

* doctor: User
* patient: User
* reason: String
* date: Date

# WebApp

The team members decided to create a simple WebApp prototype.
Doctors will access the website to use the application. The functionalities of this webapp are:

* As simple as possible.
* Doctors will have a patient's list.
* Doctors will be able to create new users (patients).
* Each patient have his personal dashboard with all the data and some charts. The website will also show some notifications if the patient's blood pressure is not normal.
* Doctors will be able to access to the patient's schedule and create new visits.
* Doctors are the responsibles of creating the new blood pressure measurements routines.


Website template code can be found [here](https://github.com/PredigSystem/PredigWebApp-prototype). Check out the [demo](https://predigsystem-webapp.herokuapp.com/login.html).
