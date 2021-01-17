# ## ### ****Software Requirements Specification
For
Employee Management System


Prepared by
            Jarin Tasnim Mim
            Md.Mahfuzzaman
            Md.tarequl Islam Sarker          
           ##  North South University
            07/12/20

 Contents

## 1. Introduction
 #  1.1 Purpose
 #  1.2 Intended Audience  
 # 1.3 Intended Use
 # 1.4 Product Scope
 # 1.5 Risk Definition

## 2. Overall Description
  # 2.1 User Classes and Characteristics
 #  2.2 User Needs
  # 2.3 Operating Environment
 #  2.4 Constraints
 #  2.5 Assumptions
## 3.Requirements
# 3.1 Functional Requirements
# 3.2 Nonfunctional Requirements
 
### Chapter 1

## 1. Introduction

# 1.1 Purpose:
    The product outlined in this document is a generic software temporarily called Employee Management System. The product will work, as its name implies, to manage employees. Specifically, employees working from home, however it may be adapted to suit changing needs. The Current Revision is the first revision ever
# 1.2 Intended Audience:
    The intended audience for this document is the course instructor and our fellow students. In the future perhaps this document may be modified for other developers to read, however for now this is strictly for our classroom. The document should be read top to bottom as that is the best way to understand the document.
# 1.3 Intended use:
    No specific standard has been followed when creating this srs. Some special significance is given to font size and font decoration, i.e. bold, underlined etc. Larger font sizes are used for headings and bold font is used for titles or list items.

# 1.4 Product Scope:
    The software is a system that is relevant to the current Covid-19 situation. The goal of the software is to provide a system by which employees can be monitored and managed while working from home. Specifically, the work time for the employee will be found through various methods such as what they are viewing on their screen, are they actually working on something or not. The hope is that this software will make it easier for the employer to monitor what the employees are doing, how productive they are etc. This may also increase productivity in the employees as they will be more strictly monitored.


### Chapter 2

## 2. Overall Description

# 2.1 User Classes and Characteristics:    
# 2.1.1 Admin: They will have access to all basic functions of the software and will be in charge of reviewing the weekly reports and submitting them once checked thoroughly.
 # 2.1.2 Employee: The employee will be able to sign in and sign out. They will be able to see their reports but not modify in any way.
# 2.1.3 System: The system’s job is to perform the product functions and respond appropriately to the admin and employee queries.
# 2.2 User Needs: It is simple to understand and can be used by anyone who is not even familiar with simple employees system. It is user friendly and just asks the user to follow step by step operations by giving him few options. It is fast and can perform many operations of a company.
# 2.3 Operating Environment: The system should operate on Windows, Mac, Android, IOS. This is so that all employees can be accommodated. However, as office work is limited when performing on a phone, the ideal operating environment will be on a PC, so either Windows or Mac.
# 2.4   Constraints: Hardware limitations will be the biggest issue, as if an employee does decide to work on their phones, they must do so with a degree of flexibility as they can be accommodated only so much.
# 2.5 Assumptions: 
2.5.1. It is assumed that the user is familiar with the basic computer fundamentals. 
2.5.2. Timely backup of data should be taken to avoid data loss in case of system crash. 
2.5.3. The use of pirated software should be avoided as it may lead to data loss and system crashes due to viral infections. 
2.5.4. Floppies and other removable media should be scanned for viruses before use. 
2.5.5. Proper configuration of the client, database server and network is necessary for the system to function as intended. 2.5.6. It is assumed that the maintenance of the database will be assigned to the authorized person only. 
2.5.7. Only authorized persons will be allowed inside the server room.
### Chapter 3


## 3. Functional Requirements

# 3.1. User Interfaces: The following images are some examples of what we are trying to achieve:


# 3.1.1. LOGIN PAGE
User name:

Password:

 


# 3.2. Hardware Interfaces: The system will gather data from the monitor. The system will ideally also gather data from the input devices. This will help the system calculate the working hours of the employee. All the inputs will not be used and there will be algorithms to ensure that the system does not store more data than necessary.
# 3.3. Software Interfaces: For now we will assume that all the employees will use Microsoft Office and some internet browser. For the browser, we may add a browser integration. For Office, we will take help from the browser.
# 3.4. Communications Interfaces: The software must send emails to notify either the admin or employees of certain situations. The software may email employees reports to the admin, it may send the employee report to the employee so that they may review their work etc.
# 3.5. Some   business requirements have not been mentioned as this software is not being made for commercial use. As such, if a company were to approach for use of the product, business requirements will be determined through meeting with them.
# 3.6. Legal requirements have not been mentioned either. While copyright law and such may be acquired, we are creating the software as open-source software and so legal requirements may not apply

## 4.  Nonfunctional Requirements

# 4.1. Performance Requirements:
    4.1.1. The system must be able to load in 2-3 seconds. The hope is that the delay will be as slow as possible. 2-3 seconds is a viable goal and it is also fast enough that disruptions at work is not an issue.
    4.1.2. The system must be able to handle 100 employees. As this is being made for a project we are not planning to make it handle an immense workload. Also, most companies, at least small scale ones, will not need more than a 100 employees.
    4.1.3. The functions should be carried out instantaneously or at least as fast as possible. Hopefully it can be in the 2-3 second range given above or even faster.
# 4.2. Safety Requirements:
Loss of data from the server being offline is a possibility. So the server must have enough backup power that it does not suddenly go offline during the workday.
# 4.3. Security Requirements:
    4.3.1. The first login from the Admin will require a two-factor authentication. First, the Admin must verify themselves using an OTP service. After that the Admin will create a profile and password. Two-factor authentication will be used, so the Admin will receive another OTP. Once the Admin is successfully verified, the privileges will be granted.
    4.3.2. The employees will have to verify themselves when creating their accounts. They will do this via a workplace invitation link sent to their emails. All they have to do is click on it and then they can create their accounts like the admin.     
    4.3.3. If there is inactivity for five minutes, the session will expire.
    4.3.4. If login attempts are failed three times consecutively, the user will be locked out of their account. They will have to then verify themselves using an OTP and a PIN issued during the time of account creation.
    4.3.5. Forgotten passwords will be resolved by the OTP.
    4.3.6. Any issued OTP will last for 5 minutes.
4.4. Software Quality Attributes: The main focus will be on the following:
    4.4.1. Adaptability: We will try to make the software as generic as possible so that it can be adapted to suit the needs of individual businesses. The core functionality of the product will not change however.
    4.4.2. Flexibility: There will also be as much flexibility as possible. Changes can be made without losing the core function of the software and the software can even be improved through in-house tinkering with the source code. There will be some information in a readme file with the software detailing the things that should not be changed in the code.
    4.4.3. Maintainability: Without a high degree of maintainability a product is functionally useless. We hope to achieve a high level of maintainability to satisfy the business or company.
    4.4.4. Portability: Initially the system will be built for windows. Then we will adapt the system to work on other Operating Systems. As there may be a variety of devices that employees may use, we need a high degree of portability.
    4.5. Business Rules:
            4.5.1. Admins will receive admin functionality. Which means that apart from logging in and out, they will be able to edit the reports made by the system. They will be the sole people responsible for submitting the report.
            4.5.2. Employees will be able to log in and out. They will be able to clock in, which will be the cue for the system to start monitoring. 6.



