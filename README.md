# 8.- Containerized Flask Application using Docker, ECR & ECS

## Project Overview
This project demonstrates how to **containerize a Flask application using Docker** and deploy it on AWS using ECR and ECS.

The application is packaged into a Docker container and deployed in a scalable cloud environment.

---

## Objective
To:
- Containerize a Python Flask app  
- Push Docker image to AWS ECR  
- Deploy container using ECS  
- Understand container-based deployment  

---

## AWS Services Used

- :contentReference[oaicite:0]{index=0} – Containerization platform  
- Amazon ECR – Stores Docker images  
- Amazon ECS – Runs containerized applications  
- Amazon VPC – Networking setup  
- Security Groups – Controls traffic access  

---

## Architecture Flow

Flask App → Docker → ECR → ECS → Public Access

---

## Features

- ✅ Flask app containerized using Docker  
- ✅ Docker image stored in ECR  
- ✅ ECS used for deployment  
- ✅ Scalable and production-ready architecture  

---

## Project Components

### 1. Flask Application
- Simple Python web application  

---

### 2. Docker Setup
- Created Dockerfile  
- Built Docker image  
- Tested locally  

<img width="1251" height="450" alt="Screenshot 2026-04-29 172327" src="https://github.com/user-attachments/assets/595bb904-e3cc-447c-acb2-90e08b5a30a8" />


<img width="1264" height="525" alt="Screenshot 2026-04-29 172414" src="https://github.com/user-attachments/assets/080805e2-61c4-4a67-8ec9-4e6d805cc6d2" />


3. Amazon ECR
-Created repository
-Pushed Docker image

<img width="1575" height="495" alt="Screenshot 2026-04-29 172555" src="https://github.com/user-attachments/assets/1bdf47bd-441d-48f0-b3fb-0cb318610f9d" />

4. VPC Configuration

   <img width="1712" height="597" alt="Screenshot 2026-04-29 172738" src="https://github.com/user-attachments/assets/53ede3fe-11f6-4221-a33a-5228f18fa4a6" />

5.Subnet

<img width="1716" height="702" alt="Screenshot 2026-04-29 172830" src="https://github.com/user-attachments/assets/1069571f-3215-44a5-9d38-679c08230395" />

6. Internet Gateway

   <img width="1564" height="278" alt="Screenshot 2026-04-29 173008" src="https://github.com/user-attachments/assets/4f41949b-d2c2-4fa4-a7d9-6407578b8a85" />


7. Security Groups

   <img width="1411" height="534" alt="Screenshot 2026-04-29 173138" src="https://github.com/user-attachments/assets/62dc5c5f-5fd0-42ce-8fb1-c60da1504402" />

8. ECR:

 <img width="1637" height="513" alt="Screenshot 2026-04-29 173308" src="https://github.com/user-attachments/assets/aff8f9f1-f077-4ff8-9799-1aa30d29c03a" />


9. Output:

   <img width="1643" height="272" alt="Screenshot 2026-04-29 173404" src="https://github.com/user-attachments/assets/243e9cd2-f8fe-41d5-b1db-1c168aadeb6e" />

## Conclusion
This project demonstrates how to deploy a containerized application on AWS, making applications scalable, portable, and efficient.
