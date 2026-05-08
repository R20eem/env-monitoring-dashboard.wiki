### TensorFlow compatibility
 
Upgrading to Python 3.13 broke TensorFlow imports. The root cause was Python 3.13 removing `distutils` from the standard library, while TensorFlow 2.16 still expects it to be there. The failure happened before any code ran, with an immediate `ModuleNotFoundError`.
 
The resolution required me downgrading to Python 3.12. This restored `distutils`, but didn't fix the issue on its own. `setuptools` also needed to be treated as a runtime dependency rather than a build tool. `import setuptools` was placed as the first import in `backend/app/main.py`, so it was ahead of anything TensorFlow-related. This enables `setuptools` to register its `distutils` shim into `sys.modules` before TensorFlow's startup sequence looks for it.
 
### Hardcoded IP addresses
 
The IP of whichever machine was running was hardcoded in the backend at the time, which produced different `API_BASE` values across the frontend. `auth.js` targets `http://127.0.0.1:8000` for farmer registration and a commented-out `http://172.20.10.4:8000`. `blog.js` and `researcher.js` both declare a `const API_BASE = 'http://127.0.0.1:8000'` at the top of the file.
 
However, `login.html` handles this another way. It constructs an `API_BASE` dynamically from `window.location.protocol` and `window.location.hostname`. Unfortunately, it was not regularly applied across the other files.
 
### CORS Configuration
 
The initial CORS setup in `main.py` contains three specific allowed origins tied to VS Code Live Server addresses across different machines. Since the frontend address changed depending on who was running it, the hardcoded allowlist always had the potential of causing CORS failures during development. This allowlist is now commented out and preserved, and replaced with `allow_origins=["*"]` with `allow_credentials` set to `True`. This will need updated before deploying to production.
 
### Paired database support with SQLite and PostgreSQL
 
Rather than committing to one database engine, the application supports both SQLite and PostgreSQL through a single code path in `backend/app/database.py`. The database used is determined by the `DATABASE_URL` environment variable. This defaults to `sqlite:///./envmonitor.db` if not set. PostgreSQL does not require this argument, however, the `connect_args` block is conditionally set to `{"check_same_thread": False}` for SQLite connections.
 
Switching to PostgreSQL requires only setting the environment variable. `psycopg2-binary` is already in `requirements.txt`, and `backend/.env.example` includes template lines for both options.