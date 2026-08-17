# Rahat_CaloryCounter-main

---

## Installation

### Prerequisites
- Python 3.8 or later
- pip

### Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/codexvisual/Rahat_CaloryCounter-main.git
   cd Rahat_CaloryCounter-main
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   # Linux/macOS
   source venv/bin/activate
   # Windows
   venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Run database migrations:
   ```bash
   python manage.py migrate
   ```
5. Start the server:
   ```bash
   python manage.py runserver
   ```
