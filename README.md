**OpenCircle** is an open-source social media platform built with Django, specifically designed to provide a safe, secure, and inclusive environment for **specially-abled individuals**.

[Check out the live site!](https://opencircleweb.pythonanywhere.com/)


## Why and How I built this

The main motivation to build this was the disrespect often shown to disabled people in mainstream social media apps like instagram, and also build my first ever full stack web app ever in the process. I built this using popular programming languages and a certain niche framework, refer to tech stack for details. (On a side note, this site is mostly responsive asw, heres a couple of images)

<img width="720" height="1420" alt="Screenshot_20261203_201120" src="https://github.com/user-attachments/assets/2e5d66cd-8d85-4a51-a1f3-6ffc886d6879" />
<img width="1920" height="898" alt="image" src="https://github.com/user-attachments/assets/c47ff0bb-476e-410f-b1d6-362a8f281c95" />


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

## For Grandma reviewers

* The site was built with three challenging demands in mind, more like constraints or restrictions or whatever you wanna call it:
* It uses the web speech synthesis api for text to speech mechanism for messages for dyslexic people.
* It leverages web speech recognition api for speech to text in the post text box.
* It uses HTMX to implement client side routing, i.e place views in browsers memory using pushState on client side. It implements this feature for 3 of the links present on the landing page, i.e the total views, suggestions and users stats which on clicked make the web app behave as a SPA. This feature is also supported for whenever you wanna check somebody's account out without forcing full page refresh. 


---

##  Contact

For any inquiries or feedback, feel free to reach out via the contact section on our landing page.

---

