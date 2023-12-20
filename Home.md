### Structural
+ Create new remote GitHub repo
+ Create back-end directory
    + `mkdir flask_app`
+ Create root *.gitignore*, including everything to ignore for the front end and the back end
    + `touch .gitignore`
        + Add *next.config.js*
+ Create *.env*
    + `touch .env .env.example`
        ```
        FLASK_APP=flask_app
        FLASK_ENV=development
        ```
+ Create *.flaskenv*
    + `touch .flaskenv`
        ```
        FLASK_APP=flask_app
        ```
+ Link local and remote repos
    + `git remote add origin <remote-link>`
	+ If you accidentally add this file late: [Note: Adding .gitignore Late](#note-adding-gitignore-late)
+ Create front-end skeleton via Next.js
    + `npx create-next-app@latest`
        + What is your project named? **react-app**
        + Would you like to use Tailwind CSS with this project? **No**
        + Would you like to customize the default import alias? **No**
+ *next.config.js*
    ```js
    /** @type {import('next').NextConfig} */

    const API_URL ='http://localhost:5000';

    const nextConfig = {
        env: {
            JWT_SECRET_KEY: 'ndqoj93ij32j9p230fi239fn93',
            API_URL,
        },
        async rewrites() {
            return [
                {
                    source: '/api/:path*',
                    destination: `${API_URL}/:path*`,
                },
            ]
        }
    };

    module.exports = nextConfig;
    ```
### Back End
[To front end](#front-end) | [To middleware](#middleware)
+ Navigate to back end: `..` > `cd flask_app`
+ If your computer doesn’t have the latest Python version: [Note: Updating Python](#note-updating-python)
+ Create virtual environment: `pipenv install`
+ Activate virtual environment: `pipenv shell`
	+ If you don’t automatically see a new shell trigger (directory in parentheses to the left of command line): [Note: Activating Python Environment](#note-activating-python-environment)
+ So SQLAlchemy can communicate with PostgreSQL: `pipenv install psycopg2-binary`
+ Database setup (if Postrgres is not updated, see [Note: Upgrading Postgres](#note-upgrading-postgres)):
    ```SQL
    CREATE USER <username> WITH PASSWORD '<password>' CREATEDB;
    CREATE DATABASE <database_name> WITH OWNER <username>;
    ```
+ Update environment files:
    ```
    // in the .env
    DATABASE_URL=postgresql://<username>:<password>@localhost/<database_name>

    // in the .env.example
    DATABASE_URL=
    ```
+ `pipenv install Flask`
+ Check version installed: `flask --version`
+ Create directory skeleton: `mkdir routes models forms seeds`
+ Create init files, akin to an *index.js* files (they will shorten imports throughout the codebase):
`cd <folder-name>` > `touch __init__.py` > add the following:
    ```py
    # For files without classes:
    # Nothing needed, the init file's presence is sufficient
    # For files with classes:
    from .<file-name> import <class-name>
    ```
+ Download dependencies 
    ```shell
    pipenv install ts-node pytest pycodestyle pylint rope flask\
    flask-sqlalchemy alembic flask-migrate python-dotenv\
    psycopg2-binary sqlalchemy wtforms flask-wtf flask_login faker
    ```
+ `touch config.py`
    ```py
    import os

    class Config:
        """Configuration class."""

        JWT_SECRET_KEY = os.environ.get('JWT_SECRET_KEY')
        SQLALCHEMY_TRACK_MODIFICATION = False
        SQLALCHEMY_DATABASE_URI = os.environ.get('DATABASE_URL')
        SQLALCHEMY_ECHO = True
    ```
+ `cd seeds` > `touch users.py`
    ```py
    from flask_app.models import db, User
    from faker import Faker

    # body content
    ```
    + for body content, see [Note: Users Seed Body Content](#note-users-seed-body-content)

+ `touch __init__.py`
    ```py
    from flask.cli import AppGroup
    from .users.py import seed_users, undo_users

    #body content
    ```
    + for body content, see [Note: Init Seed Body Content](#note-init-seed-body-content)
+ `..` > `touch __init__.py`
    ```py
    import os
    from flask import Flask, request, redirect
    from flask_cors import CORS
    from flask_migrate import Migrate
    from flask_wtf.csrf import generate_csrf
    from flask_login import LoginManager
    from .routes.auth_routes import auth_routes

    from .models import db, User

    from .seeds import seed_commands

    from .config import Config

    # body content
    ```
    + for body content, see [Note: Root Init Body Content](#note-root-init-body-content)
+ `cd forms` > `touch login_form.py`
     ```py
    from flask_wtf import FlaskForm
    from wtforms import StringField, PasswordField
    from wtforms.validators import DataRequired, Length, ValidationError
    from flask_app.models import User

    # body content
    ```
    + for body content, see [Note: Login Form Body Content](#note-login-form-body-content)
+ `cd forms` > `touch signup_form.py`
     ```py
    from flask_wtf import FlaskForm
    from wtforms import StringField, PasswordField
    from wtforms.validators import DataRequired, Length, ValidationError
    from flask_app.models import User
    import re

    # body content
    ```
    + for body content, see [Note: Signup Form Body Content](#note-signup-form-body-content)
+ `..` > `cd models` > `touch db.py`
    ```py
    from flask_sqlalchemy import SQLAlchemy

    db = SQLAlchemy()
    ```
+ `touch user.py`
    ```py
    from datetime import datetime
    from flask_app.models import db
    from werkzeug.security import generate_password_hash, check_password_hash
    from flask_login import UserMixin

    # body content
    ```
    + for body content, see [Note: User Model Body Content](#note-user-model-body-content)
+ `..` > `cd routes` > `touch auth_routes.py`
    ```py
    """Auth routes."""

    from flask import Blueprint, request
    from flask_app.forms.login_form import LoginForm
    from flask_app.forms import LoginForm, SignupForm
    from flask_app.models import db, User
    from flask_login import current_user, login_user, logout_user

    # body content
    ```
    + for body content, see [Note: Auth Routes Body Content](#note-auth-routes-body-content)
+ `../..`  > initialize, migrate, and run database
    ```shell
    flask db init # auto creates a folder called migrations
    flask db migrate
    flask run
    ```
    + restart shell if you get an error that states the following: `Error: No such command 'db'`
+ Seed database
    ```shell
    flask db upgrade # makes table visible in Postgres GUI
    flask seed all
    ```
+ For other useful database commands, see [Note: Useful Database Commands](#note-useful-database-commands)

### Front End
[To back end](#back-end) | [To middleware](#middleware)
+ If your system doesn't have the latest node version
    + List all node versions available: `nvm ls`
    + Download latest version: `nvm install <latest-version>`
    + Set version globally: `nvm alias default <latest-version>`
+ `../..` > `cd react-app`
+ Create *.nvmrc* file and set node version:
    + `node -v > .nvmrc`
    + `nvm use` will align you with the codebase's set version
+ Download dependencies
    ```shell
    npm i @mui/material @emotion/react @emotion/styled
    ```
+ Configure ESLint for codebase
    + TypeScript ESLint: `npm install --save-dev @typescript-eslint/parser @typescript-eslint/eslint-plugin eslint typescript`
    + JavaScript Airbnb: `npx install-peerdeps --dev eslint-config-airbnb` 
    + Typescript Airbnb: `npm install eslint-config-airbnb-typescript @typescript-eslint/eslint-plugin @typescript-eslint/parser --save-dev`
    + Change *.eslintrc.js* to the following
        ```js
        module.exports = {
        extends: ['airbnb', 'airbnb-typescript', 'next/core-web-vitals', 'eslint:recommended', 'plugin:@typescript-eslint/recommended'],
        root: true,
        overrides: [
            {
            files: ['*.d.ts', '*.ts', '*.tsx'],
            parser: '@typescript-eslint/parser',
            parserOptions: {
                project: './tsconfig.json',
                tsconfigRootDir: __dirname
            },
            plugins: ['@typescript-eslint'],
            rules: {
                'import/extensions': [
                'error',
                'ignorePackages',
                {
                    '': 'never', // Fixes: Missing file extension for "@/xyz" eslint(import/extensions)
                }
                ],
                'react/jsx-props-no-spreading': 0,
                '@typescript-eslint/explicit-function-return-type': 'error'
            }
            }
        ]
        }
        ```
    + Make the following edits in the *tsconfig.json*
        ```json
        ...
        "sourceMap": true, // this allows for browsers to display original code while debugging
        ...
        // this governs the module path aliases for imports
        "paths": {
            "@/*": ["./src/app/*"], // "./src/app/" or "../../" will be replaced by "@" in imports
        }
        ...
        // this applies this file's TypeScript configuration to all the matched paths
        "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts", "**/*.js"],
        ...
        ```
    + 

### Middleware
[To back end](#back-end) | [To front end](#front-end)
+ Download dependencies
    ```shell
    npm i npm install next-auth jsonwebtoken
    ```

### Deployment
+ Create Dockerfile
    + `..` > `touch Dockerfile`
    + For body content, see [Note: Dockerfile Body Content](#note-dockerfile-body-content)
+ Freeze Pipfile versions in *requirements.txt*
    + `pipenv requirements > requirements.txt`
+ Set fixed Pipfile package versions
    + `pipenv install -r requirements.txt`
        + Command should result in the following
            ```
            # before command, * analogous to ^ in package.json
            example-package = "*"
            
            # after command
            example-package = "==2.0.15"
            ``` 
+ Fly.io deployment
    + First time: 
        + make Fly.io account > `brew install flyctl`
    + `flyctl auth login` > authenticate in browser
    + `flyctl launch`
    + Follow terminal instructions
    + Store credentials that are given in the terminal
        + Add `private.md` to *.gitignore*
        + `touch private.md` > add credentials
    + If you get the following error:
        ```
        WARNING The app is not listening on the expected
        address and will not be reachable by fly-proxy.
        You can fix this by configuring your app to listen
        on the following addresses:
        - 0.0.0.0:8000
        ```
        + See [Note: Configuring Flask Host and Port](#note-configuring-flask-host-and-port)
    + See [Note: Link to GitHub Actions and Deploy](#note-link-to-github-actions)
    + See [Note: Launch Application](#note-launch-application)
    + Migrate and seed remote database
        ```
        fly ssh console
        flask db upgrade
        flask db migrate
        flask seed all
        ```
    + Exit shell and open app:
        ```
        exit
        fly open
        ```
---
### Explication

##### Note: Adding .gitignore Late
+ `git rm -r --cached node_modules`
+ `git commit -m “deleted node_modules git cache”`
+ `git push`	

##### Note: Updating Python
+ `pyenv install <latest-python version, found by pyenv install --list>`
	+ If you get the following error: `xcrun: error: invalid active developer path`
	+ `xcode-select --install`
		+ rerun `pyenv install <latest-python version>`
+ Set default python to run on system: `pyenv global <newly-downloaded-latest-python-version>`

##### Note: Activating Python Environment
[To back end](#back-end)
+ `cmd ,`
+ search *activate*
+ assure the following are checked in *User* and *Workspace*:
    ```
    Python > Terminal: Activate Env in Current Terminal
    Python > Terminal: Activate Environment
    ```
+ `cmd shift p`
+ click *Python: Select Interpreter*
+ select the recommended version from the dropdown
    + e.g.: *Python 3.9.7 64-bit ('.venv': pipenv) Recommended*

##### Note: Upgrading Postgres
[To back end](#back-end)
+ Update Homebrew: `brew update`
+ Update Postgres: 
    + From minor version to minor version: `brew upgrade @<current-major-version>`
    + From major version to major version
        + Research how to delete particular Postgres version through Homebrew
        + `brew install @<newest-major-version>`
        + Heed the Homebrew *caveats* section and if it suggests a shell command to modify system files like .zshrc, assure to navigate to that file to see that the change is implemented correctly
    + Restart Postgres
        + `brew services restart postgresql@15`, equivalent to:
            + `brew services stop postgresql@15`
            + `brew services start postgresql@15` (assures Postgres is automatically started at login to the computer)
    + Restart terminals (including integrated terminals)
    + `postgres --version` should show expected version

##### Note: Users Seed Body Content
[To back end](#back-end)
```py
...

fake = Faker()

def seed_users():
    """Seed the users."""
    johnny_appleseed = User(username='Johnny Appleseed', email='jseed@email.com', password='password')
    db.session.add(johnny_appleseed)
    
    demo = User(username='Demo', email='demo@email.com', password='password')
    db.session.add(demo)

    db.session.commit()

def undo_users():
    """Undo users seed.
    
    `TRUNCATE` removes all the data from the table,
    `RESET IDENTITY` resets the auto incrementing primary key,
    `CASCADE` deletes any dependent entities.
    """
    db.session.execute('TRUNCATE users RESTART IDENTITY CASCADE;')
    db.session.commit()
```

##### Note: Init Seed Body Content
[To back end](#back-end)
```py
"""CLI seed commands.

They can be viewed by `flask seed --help`.
"""

...

seed_commands = AppGroup('seed')

@seed_commands.command('all')
def seed():
    """Create the `flask seed all` command."""
    seed_users()

@seed_commands.command('undo')
def undo():
    """Create the `flask seed undo` command."""
    undo_users()
```

##### Note: Root Init Body Content
[To back end](#back-end)
```py
...

app = Flask(__name__)

login = LoginManager(app)
login.login_view = 'auth.unauthorized'

@login.user_loader
def load_user(id):
    """Load a user from session."""
    return User.query.get(int(id))

app.cli.add_command(seed_commands)

app.config.from_object(Config)
app.register_blueprint(auth_routes, url_prefix='/api/auth')

db.init_app(app)
Migrate(app, db)

CORS(app)

@app.before_request
def https_redirect():
    """Assure, in production, that requests made over HTTP are redirected to HTTPS."""
    if os.environ.get('FLASK_ENV') == 'production':
            if request.headers.get('X-Forwarded-Proto') == 'http':
                 url = request.url.replace('http://', 'https//:', 1)
                 moved_permanently_status_code = 301
                 return redirect(url, code=moved_permanently_status_code)
            
@app.after_request
def inject_csrf_token(response):
    """Set cross-site request forgery (CSRF) token.

    If a user clicks on a malicious link while logged into an unprotected site,
    a bad actor can exploit the fact that a session token is active and send a
    POST request to that site, acting as the user. To protect against this, a random
    and unique token is generated upon each HTTP request. It is a shared secret between
    the client and the server and thus prevents the bad actor from successfully imitating the
    user through a POST request alone.

    Setting the SameSite attribute to strict on the cookie assures that the cookie is only
    included in requests made on the site which prevents the authentication of requests made
    off the site. There is also the option of setting it to lax which includes the cookie only
    if the request is a GET and initiated by the user, not a script.
    """
    response.set_cookie(
        'csrf_token',
        generate_csrf(),
        secure=True if os.environ.get('FLASK_ENV') == 'production' else False,
        samesite='Strict' if os.environ.get(
             'FLASK_ENV') == 'production' else None,
        httponly=True)
    return response

@app.route('/', defaults={'path': ''})
@app.route('/<path:path>')
def react_root(path):
     """Serve static React app files."""
     if path == 'favicon.ico':
          return app.send_static_file('favicon.ico')
     return app.send_static_file('index.html')
```

##### Note: Login Form Body Content
[To back end](#back-end)
```py
...

def user_exists(form, field):
    """Check if user exists."""
    email = field.data
    user = User.query.filter(User.email == email).first()
    if not user: raise ValidationError('Email not found.')

def password_matches(form, field):
    """Check if password matches."""
    password = field.data
    email = form.data['email']
    user = User.query.filter(User.email == email).first()
    if not user: raise ValidationError('No such user exists.')
    if not user.check_password(password): raise ValidationError('Incorrect password.')

class LoginForm(FlaskForm):
    """Login form class."""
    email = StringField('email', validators=[DataRequired(message='Email is required!'), user_exists])
    password = PasswordField('password', validators=[Length(min=8, max=255, 
        message='Passwords must be between 8 and 255 characters, inclusively!'),
        DataRequired(message='Password is required!'), password_matches])
```

##### Note: Signup Form Body Content
[To back end](#back-end)
```py
def email_exists(form, field):
    """Check if email is in use."""
    email = field.data
    user = User.query.filter(User.email == email).first()
    if user: raise ValidationError('Email address already in use.')

def username_exists(form, field):
    """Check if username is in use."""
    username = field.data
    user = user.query.filter(User.username == username).first()
    if user: raise ValidationError('Username already in use.')

def proper_password(form, field):
    """Check if password meets character and length requirements.
    
    Runs the user input against regex to see if it has an uppercase
    letter, lowercase letter, symbol, and number. It also determine
    if the length specification (8 characters) is met.
    """
    validation_errors = []
    password = field.data

    lowercase_letter_present = bool(re.search(r'[a-z]', password))
    uppercase_letter_present = bool(re.search(r'[A-Z]', password))
    number_present = bool(re.search(r'[0-9]', password))
    symbol_present = bool(re.search(r'[\`\~\!\@\#\$\%\^\&\*\(\)\-\_\=\+\[\{\}\]\\\|\;\:\'\"\,\<\.\>\/\?]', password))

    if not lowercase_letter_present: validation_errors.append('At least one lowercase letter is required in the password.')
    if not uppercase_letter_present: validation_errors.append('At least one uppercase letter is required in the password.')
    if not number_present: validation_errors.append('At least one number is required in the password.')
    if not symbol_present: validation_errors.append('At least one symbol is required in the password.')

    if len(validation_errors): raise ValidationError(' '.join(validation_errors))

    class SignupForm(FlaskForm):
        """Signup form class."""

        username = StringField('username', validators=[DataRequired(message='Username is required!'), username_exists])
        email = StringField('email', validators=[DataRequired(message='Email is required!'), email_exists])
        password = PasswordField('password', validators=[Length(min=8, max=255,
            message='Passwords must be between 8 and 255 characters, inclusively!'),
            DataRequired(message='Password is required!'), proper_password])
```

##### Note: User Model Body Content
[To back end](#back-end)
```py
...

class User(db.Model, UserMixin):
    """User model class.
    
    Since User is passed to flask_login at the login route,
    these methods are available on current_user.    
    """

    __tablename__ = 'users'

    id = db.Column(db.Integer, primary_key=True)
    email = db.Column(db.String(255), nullable=False, unique=True)
    hashed_password = db.Column(db.String(255), nullable=False)
    username = db.Column(db.String(40), nullable=False, unique=True)
    created_at = db.Column(db.DateTime, nullable=False, default=datetime.now())
    updated_at = db.Column(db.DateTime, nullable=False, default=datetime.now())

    @property
    def password(self):
        """Password definition."""
        return self.hashed_password

    @password.setter
    def password(self, password):
        """Hash and salt password."""
        self.hashed_password = generate_password_hash(password)

    def check_password(self, password):
        """Check password against a given salted and hashed password value."""
        return check_password_hash(self.password, password)

    def to_dict(self):
        """Make selected columns into dictionary."""
        return {
            'id': self.id,
            'username': self.username,
            'email': self.email,
        }
```

##### Note: Auth Routes Body Content
[To back end](#back-end)
```py
...

auth_routes = Blueprint('auth', __name__)

def validation_errors_to_error_messages(validation_errors: list[dict]) -> list[str]:
    """Turn the WTForms validation error into a simple list."""
    errorMessages = []
    for field in validation_errors:
            for error in validation_errors[field]:
                errorMessages.append(error)
    return errorMessages

@auth_routes.route('/login')
def authenticateLogin():
    """Authenticate user login."""
    if current_user.is_authenticated:
        return current_user.to_dict()
    return { 'errors': ['Unauthorized'] }
     
@auth_routes.route('/signup')
def authenticateSignup():
     """Authenticate user signup."""
     if current_user.is_authenticated:
          return current_user.to_dict()
     return { 'errors': ['Unauthorized'] }

@auth_routes.route('/login', methods=['POST'])
def login():
     """Log a user in. Give context to flask_login."""
     form = LoginForm()
     form['csrf_token'].data = request.cookies['csrf_token']
     if form.validate_on_submit():
          user = User.query.filter(User.email == form.data['email']).first()
          login_user(user)
          return user.to_dict()
     return { 'errors': validation_errors_to_error_messages(form.errors) }, 401

@auth_routes.route('/logout')
def logout():
     """Log out a user."""
     logout_user()
     return { 'message': 'User logged out.' }

@auth_routes.route('/signup', methods=['POST'])
def sign_up():
     """Create a new user and log that user in."""
     form = SignupForm()
     form['csrf_token'].data = request.cookies['csrf_token']
     if form.validate_on_submit():
          user = User(
               username=form.data['username'],
               email=form.data['email'],
               password=form.data['password']
          )
          db.session.add(user)
          db.session.commit()
          login_user(user)
          return user.to_dict()
     return { 'errors': validation_errors_to_error_messages(form.errors) }, 401
```

##### Note: Useful Database Commands
[To back end](#back-end)
```shell

# initializing database
flask db init
flask db migrate
flask run

# updating database (new tables must be added to imports in __init__.py at routes directory root)
flask db upgrade
flask seed all
flask run

# reseeding
flask seed undo
flask db upgrade
flask seed all

# remigrating (needed after model changes)
flask db migrate
flask db upgrade
```

##### Note: Dockerfile Body Content
[To deployment](#deployment)
```dockerfile
FROM node:<version-for-your-system> AS build-stage

WORKDIR /react-app
COPY react-app/. .

# Set REACT_APP_BASE_URL during build time
ENV REACT_APP_BASE_URL=https://your-app-name.deployement-site.com/

# Build React app
RUN npm install
RUN npm run build

FROM python:<version-for-your-project>

# Set up Flask environment
ENV FLASK_APP=flask_app
ENV FLASK_ENV=production
ENV SQLALCHEMY_ECHO=True

EXPOSE 8000

WORKDIR /var/www
COPY . .
COPY --from=build-stage /react-app/build/* app/static/

# Install Python dependencies
RUN pip install -r requirements.txt
RUN pip install psycopg2

# Run Flask environment
CMD gunicorn app:app
```

##### Note: Configuring Flask Host and Port
[To deployment](#deployment)
+ Add to *.flask.env*
    ```
    ...
    FLASK_RUN_HOST='0.0.0.0'
    FLASK_RUN_PORT=8000
    ```

##### Note: Link to GitHub Actions
[To deployment](#deployment)
+ Get deployment token: `fly tokens create deploy`
+ Go to GitHub > Select *Settings* > Under *Secrets and variables* select *Actions* > Create new repository secret called *FLY_API_TOKEN* and paste deployment token into the value section
+ `mkdir -p .github/workflows` > `touch fly.yml`
    ```yml
    name: Project Name
    on:
    push:
        branches:
        - main
    jobs:
    deploy:
        name: Deploy app
        runs-on: ubuntu-latest
        steps:
        - uses: actions/checkout@v3
        - uses: superfly/flyctl-actions/setup-flyctl@master
        - run: flyctl deploy --remote-only
            env:
            FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}
    ```

##### Note: Launch Application
[To deployment](#deployment)
+ *Dockerfile*
    + Alter
    `EXPOSE <default-port>` -> `EXPOSE 8080`
+ *fly.toml*
    + Add
        ```toml
        [env]
        PORT = "8080"
        ```
    + Alter
    `internal_port = <default-port>` -> `internal_port = 8080`
+ *.flaskenv*
    + Add
        ```
        ...
        FLASKENV='0.0.0.0'
        FLASK_RUN_PORT=8080
        ```
+ *package.json*
    + Alter
    `"proxy": "http://localhost:<default-port>"` -> `"proxy": "http://localhost:8080"`
+ Add *.env* secret key to fly.io
    ```
    flyctl secrets set SECRET_KEY=<secret_key>
    ```