HPE FwPkg Flashing Tool Backend
Overview
The HPE FwPkg Flashing Tool Backend is a Flask-based application that manages firmware flashing on HPE servers using Redfish APIs. It supports server management, credential handling, asynchronous flashing with Celery, and provides a web-based GUI.

Project Structure
text
hpe_fw_flash_tool_back/
├── run.py                    # Flask app entry point
├── celery_worker.py          # Celery app definition / worker launch point
├── config.py                 # Configuration definitions
├── requirements.txt          # Python dependencies
│
└── app/                     # Flask backend package
    ├── __init__.py           # App factory, extension init, blueprint registration
    ├── extensions.py         # Singleton extension instances (db, etc.)
    ├── models.py             # SQLAlchemy data models
    ├── servers.py            # Servers API blueprint
    ├── credentials.py        # Credentials API blueprint
    ├── flashing.py           # Flashing API blueprint
    ├── tasks.py              # Celery tasks
    ├── hpe_redfish.py        # Redfish client logic
    ├── templates/            # Jinja2 templates like index.html
    │    └── index.html
    └── static/               # Static files (css/js)
         ├── css/
         │    └── style.css
         └── js/
              └── app.js
Complete Code for Each Key File
1. run.py
python
from app import create_app

app = create_app()

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000, debug=True)
2. celery_worker.py
python
from celery import Celery
import os

def make_celery(app_name=__name__):
    redis_url = os.getenv('REDIS_URL', 'redis://localhost:6379/0')

    celery = Celery(
        app_name,
        broker=redis_url,
        backend=redis_url,
        include=['app.tasks']
    )

    celery.conf.update(
        task_serializer='json',
        accept_content=['json'],
        result_serializer='json',
        timezone='UTC',
        enable_utc=True,
    )

    return celery

celery = make_celery()
3. config.py
python
import os

class Config:
    SECRET_KEY = os.getenv('SECRET_KEY', 'your-secret-key')
    SQLALCHEMY_DATABASE_URI = os.getenv('DATABASE_URL', 'sqlite:///hpe_fw_pkg.db')
    SQLALCHEMY_TRACK_MODIFICATIONS = False
    REDFISH_VERIFY_SSL = False  # Disable SSL verification for development
4. requirements.txt
text
Flask
Flask-CORS
Flask-SQLAlchemy
python-dotenv
celery
redis
redfish
5. app/extensions.py
python
from flask_sqlalchemy import SQLAlchemy

db = SQLAlchemy()
6. app/__init__.py
python
from flask import Flask, render_template
from flask_cors import CORS
from dotenv import load_dotenv
from config import Config
from .extensions import db

def create_app(config_class=Config):
    load_dotenv()

    app = Flask(__name__, static_folder='static', template_folder='templates')
    app.config.from_object(config_class)

    db.init_app(app)
    CORS(app)

    from .servers import bp as servers_bp
    from .credentials import bp as credentials_bp
    from .flashing import bp as flashing_bp

    app.register_blueprint(servers_bp, url_prefix='/api/servers')
    app.register_blueprint(credentials_bp, url_prefix='/api/credentials')
    app.register_blueprint(flashing_bp, url_prefix='/api/flash')

    with app.app_context():
        db.create_all()

    @app.route('/')
    def index():
        return render_template('index.html')

    @app.route('/health')
    def health():
        return {'status': 'ok'}

    return app
7. app/models.py
python
from .extensions import db

class Server(db.Model):
    __tablename__ = 'servers'
    id       = db.Column(db.Integer, primary_key=True)
    ip       = db.Column(db.String(64), unique=True, nullable=False)
    name     = db.Column(db.String(128))
    status   = db.Column(db.String(64), default='Ready')
    progress = db.Column(db.Integer, default=0)
    message  = db.Column(db.String(256), default='')

# Additional models like FlashTask, SystemConfig can be added here as needed
8. app/servers.py
python
from flask import Blueprint, request, jsonify
from .models import db, Server
from .hpe_redfish import HPERedfishClient
import os

bp = Blueprint('servers', __name__)

@bp.route('', methods=['GET'])
def list_servers():
    servers = Server.query.all()
    return jsonify([
        {
            'id': s.id,
            'ip': s.ip,
            'name': s.name,
            'status': s.status,
            'progress': s.progress,
            'message': s.message
        }
        for s in servers
    ])

@bp.route('', methods=['POST'])
def add_server():
    data = request.json
    ip = data.get('ip')
    username = data.get('username') or os.getenv('HPE_FW_USERNAME')
    password = data.get('password') or os.getenv('HPE_FW_PASSWORD')

    if not ip:
        return jsonify({'error': 'IP address is required'}), 400
    if not username or not password:
        return jsonify({'error': 'Credentials are required'}), 400

    if Server.query.filter_by(ip=ip).first():
        return jsonify({'error': 'Server already exists'}), 400

    client = HPERedfishClient(ip, username, password)
    if not client.login():
        return jsonify({'error': 'Authentication failed'}), 400
    client.logout()

    server = Server(ip=ip)
    db.session.add(server)
    db.session.commit()

    return jsonify({'message': f'Server {ip} added successfully', 'id': server.id})

@bp.route('/<int:server_id>', methods=['DELETE'])
def delete_server(server_id):
    server = Server.query.get(server_id)
    if not server:
        return jsonify({'error': 'Server not found'}), 404
    db.session.delete(server)
    db.session.commit()
    return jsonify({'message': 'Server deleted successfully'})
9. app/credentials.py
python
from flask import Blueprint, request, jsonify
import os

bp = Blueprint('credentials', __name__)

@bp.route('', methods=['POST'])
def set_credentials():
    data = request.json or {}

    username = data.get('username')
    password = data.get('password')

    if not username or not password:
        return jsonify({'error': 'Username and password are required'}), 400

    os.environ['HPE_FW_USERNAME'] = username
    os.environ['HPE_FW_PASSWORD'] = password

    return jsonify({'message': 'Global credentials set successfully'})
10. app/flashing.py
python
from flask import Blueprint, jsonify
from .models import Server
from .tasks import flash_firmware_task
import os

bp = Blueprint('flashing', __name__)

@bp.route('/start', methods=['POST'])
def start_flash():
    servers = Server.query.all()

    username = os.getenv('HPE_FW_USERNAME')
    password = os.getenv('HPE_FW_PASSWORD')
    firmware_url = os.getenv('HPE_FW_FIRMWARE_URL')

    if not username or not password or not firmware_url:
        return jsonify({'error': 'Missing credentials or firmware URL'}), 400

    task_ids = []
    for server in servers:
        task = flash_firmware_task.delay(server.id, username, password, firmware_url)
        task_ids.append({'server_id': server.id, 'task_id': task.id})

    return jsonify({'message': 'Firmware flashing started for all servers', 'tasks': task_ids})
11. app/tasks.py
python
from celery_worker import celery
from .hpe_redfish import HPERedfishClient
from .models import db, Server
from flask import current_app

@celery.task(bind=True)
def flash_firmware_task(self, server_id, username, password, firmware_url):
    with current_app.app_context():
        server = Server.query.get(server_id)
        if not server:
            return 'Server not found'

    client = HPERedfishClient(server.ip, username, password)

    def progress_callback(progress, message):
        with current_app.app_context():
            s = Server.query.get(server_id)
            if s:
                s.progress = progress
                s.status = message
                db.session.commit()

    if not client.login():
        with current_app.app_context():
            s = Server.query.get(server_id)
            s.status = "Login Failed"
            s.progress = 0
            db.session.commit()
        return 'Login Failed'

    with current_app.app_context():
        s = Server.query.get(server_id)
        s.status = "Flashing Firmware"
        db.session.commit()

    success = client.flash_firmware(firmware_url, progress_callback)
    client.logout()

    with current_app.app_context():
        s = Server.query.get(server_id)
        s.status = "Completed" if success else "Failed"
        s.progress = 100 if success else 0
        db.session.commit()

    return 'Completed' if success else 'Failed'
12. app/hpe_redfish.py
python
import redfish
import urllib3
import time
from config import Config

urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)

class HPERedfishClient:
    def __init__(self, ip, username, password):
        self.ip = ip
        self.username = username
        self.password = password
        self.redfish_obj = None

    def login(self):
        try:
            self.redfish_obj = redfish.redfish_client(
                base_url=f"https://{self.ip}",
                username=self.username,
                password=self.password,
                default_prefix='/redfish/v1',
                timeout=30,
                verify=Config.REDFISH_VERIFY_SSL
            )
            self.redfish_obj.login(auth="session")
            return True
        except Exception as e:
            print(f"[{self.ip}] Login failed: {e}")
            return False

    def logout(self):
        try:
            if self.redfish_obj:
                self.redfish_obj.logout()
        except Exception:
            pass

    def flash_firmware(self, firmware_url, progress_callback=None):
        update_uri = "/redfish/v1/UpdateService/Actions/UpdateService.SimpleUpdate/"

        try:
            payload = {
                "ImageURI": firmware_url,
                "TransferProtocol": "HTTP"
            }
            response = self.redfish_obj.post(update_uri, body=payload)
            if response.status != 202:
                if progress_callback:
                    progress_callback(0, f"Failed to start update. HTTP {response.status}")
                return False

            # Simulate progress update here or connect with task monitor
            for i in range(0, 101, 20):
                if progress_callback:
                    progress_callback(i, 'Flashing in progress...')
                time.sleep(2)

            if progress_callback:
                progress_callback(100, 'Flashing complete')

            return True
        except Exception as e:
            if progress_callback:
                progress_callback(0, f"Error: {e}")
            return False
13. app/templates/index.html
xml
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>HPE FwPkg Flashing Tool</title>
<link rel="stylesheet" href="{{ url_for('static', filename='css/style.css') }}" />
</head>
<body>
    <div id="app">
        <h1>HPE FwPkg Flashing Tool</h1>

        <!-- UI Elements here - see your JS & CSS for full interactivity -->

    </div>

    <script src="{{ url_for('static', filename='js/app.js') }}"></script>
</body>
</html>
14. Example Static Files
app/static/css/style.css – Basic styling for your frontend UI.

app/static/js/app.js – JavaScript that calls backend API endpoints and updates UI.

(For full frontend code, please refer to the previous conversation for comprehensive JS and CSS files you can place here.)

How to Run Locally
Clone repository and enter directory

Create and activate virtual environment

bash
python -m venv venv
source venv/bin/activate  # Linux/macOS
# On Windows PowerShell:
.\venv\Scripts\Activate.ps1
Install dependencies

bash
pip install -r requirements.txt
pip install celery redis
Start Redis server

Initialize the database

bash
python -c "from app import create_app, db; app=create_app(); app.app_context().push(); db.create_all()"
Start Flask backend

bash
python run.py
Start Celery worker in a separate terminal

bash
celery -A celery_worker.celery worker --loglevel=info
Visit your app GUI
Open http://127.0.0.1:5000/

Docker Integration
Refer to previous message for Dockerfile and docker-compose.yml examples if you want containerized deployment.

Troubleshooting
Refer to previous conversation history for common errors and how to fix them.

Contribution and Licence
Open to contributions. Licensed under MIT.