\# 🏥 Hospital Management System



A web-based Hospital Management System developed using \*\*Python and Django\*\*. The application provides a platform for managing doctor profiles, patient registration, and appointment scheduling through a web interface.



\## ✨ Features



\### 👤 Patient Management

\- Patient registration and account creation.

\- Patient login and logout.

\- Patient profile information management.

\- Dedicated patient dashboard.

\- View personal appointment records.



\### 👨‍⚕️ Doctor Management

\- Doctor profiles linked to user accounts.

\- Organize doctors by department and specialty.

\- Search doctors by name or department.

\- Upload and update doctor profile pictures.

\- Edit professional information and biographies.



\### 📅 Appointment Management

\- Book appointments with available doctors.

\- Select appointment dates and time slots.

\- Prevent duplicate bookings for the same doctor, date, and time slot.

\- Track appointment status:

&#x20; - Pending

&#x20; - Completed

&#x20; - Cancelled

\- Doctors can view their scheduled appointments.

\- Doctors can mark appointments as completed.



\### 📊 Doctor Dashboard

\- View scheduled appointments.

\- Review appointment information.

\- Access appointment statistics through chart data.



\### 🔐 Authentication \& Administration

\- Django authentication system.

\- User registration and login forms.

\- Protected dashboard pages.

\- Django administration panel.



\## 🛠️ Technologies Used



| Technology | Purpose |

|---|---|

| Python | Backend programming |

| Django | Web framework |

| SQLite | Database |

| HTML5 | Page structure |

| CSS3 | Interface styling |

| Bootstrap 5 | UI styling |

| Django Crispy Forms | Form rendering |

| JavaScript | Frontend interactions |



\## 📂 Project Structure



```text

Hospital-System/

│

├── core/

│   ├── migrations/

│   ├── models.py

│   ├── views.py

│   ├── forms.py

│   ├── urls.py

│   └── ...

│

├── hospital\_system/

│   ├── settings.py

│   ├── urls.py

│   ├── asgi.py

│   └── wsgi.py

│

├── media/

│   └── doctors/

│

├── templates/

│

├── .gitignore

└── manage.py

```



\## 🚀 Installation \& Setup



\### 1. Clone the repository



```bash

git clone https://github.com/aymenbena03-droid/Hospital-System.git

cd Hospital-System

```



\### 2. Create a virtual environment



```bash

python -m venv .venv

```



Activate it on Windows PowerShell:



```powershell

.venv\\Scripts\\Activate.ps1

```



\### 3. Install dependencies



Install the packages used by the project:



```bash

pip install Django django-crispy-forms crispy-bootstrap5 Pillow

```



\### 4. Configure the database



The project uses SQLite by default.



Apply database migrations:



```bash

python manage.py migrate

```



\### 5. Create an administrator account



```bash

python manage.py createsuperuser

```



Follow the instructions to create your administrator credentials.



\### 6. Run the development server



```bash

python manage.py runserver

```



Open your browser and visit:



```text

http://127.0.0.1:8000/

```



The Django administration panel is available at:



```text

http://127.0.0.1:8000/admin/

```



\## 🗄️ Database Models



The application includes four main data models:



\- \*\*Department:\*\* Stores department names and descriptions.

\- \*\*Doctor:\*\* Stores doctor information, specialties, profile details, and department relationships.

\- \*\*Patient:\*\* Stores patient contact and personal information.

\- \*\*Appointment:\*\* Stores patient-doctor appointments, dates, time slots, and appointment statuses.



\## 🎯 Project Purpose



This project was developed as an academic software development project to apply Python programming, Django web development, database management, user authentication, and web application design in a healthcare management scenario.



\## 👨‍💻 Author



\*\*Aymen Bentahar\*\*



GitHub: \[@aymenbena03-droid](https://github.com/aymenbena03-droid)



\*\*Repository:\*\* \[Hospital-System](https://github.com/aymenbena03-droid/Hospital-System)



\---



\*Developed as an academic project.\*

