**OpenCircle** is an open-source social media platform built with Django, specifically designed to provide a safe, secure, and inclusive environment for **specially-abled individuals**.

[Check out the live site!](https://opencircleweb.pythonanywhere.com/)

---

##  Key Features

*   **Medical Verification:** We use medical documents to manually authenticate our opencirclers.
*   **Disability-First Design:** UI/UX is designed specifically for our targeted audience.
*   **Secure:** Built on the robust Django framework to ensure user data and privacy are always safe.

---

## Tech Stack

### **Frontend**
*   **HTML5 / CSS3** 
*   **Tailwind CSS & DaisyUI** 
*   **JavaScript & HTMX** 
*   **AOS (Animate On Scroll)** 

### **Backend & Data**
*   **Django** 
*   **SQLite3** 
*   **Python libraries (Threading, django-anymail for Resend-based email forwarding, etc.)** 




---

##  Getting Started

### **Prerequisites (Can be installed via requirements.txt, read on for more :p)**
*   Python 3.14
*   Linux/Windows PC

### **Installation**
1.  **Clone the repository:**
    ```bash
    git clone https://github.com/pratikkumararyan/opencircle.git
    cd OpenCircle
    ```
2.  **Install dependencies [FOR LINUX]:**
    ```bash
    pip install email-validator django-anymail -r reqsLinux.txt
    ```
3.  **Install dependencies [FOR WINDOWS]:**
    ```bash
    pip install email-validator django-anymail -r reqsWindows.txt
    ```
4.  **Run migrations:**
    ```bash
    python manage.py migrate
    # Optional: Create a superuser [ADMIN ACCOUNT] with python manage.py createsuperuser
    ```
5.  **Start the server:**
    ```bash
    python manage.py runserver
    ```
6. **Voila!**

---


---

##  Contact

For any inquiries or feedback, feel free to reach out via the contact section on our landing page.

---

