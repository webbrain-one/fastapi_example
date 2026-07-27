## Project Description

FastApi Restful Api project example


## Key Features:

- Fast: Very high performance, on par with NodeJS and Go (thanks to Starlette and Pydantic). One of the fastest Python web frameworks.
- Fast Coding: Increase function development speed by approximately 200% to 300%.*
- Fewer Bugs: Reduce human (developer) induced errors by approximately 40%.*
- Intelligent: Excellent editor support. Auto-completion everywhere, reducing debugging time.
- Simple: Designed to be easy to use and learn, reducing the time spent reading documentation.
- Concise: Minimizes code repetition. Rich functionality achieved through different parameter declarations. Fewer bugs.
- Robust: Production-ready code. Includes automatically generated interactive documentation.
- Standardized: Based on (and fully compatible with) open standards for APIs: OpenAPI (formerly known as Swagger) and JSON Schema.

## Project Tech Stack

**Fastapi:** Used for web service construction  
**Tortoise-orm:** Python asynchronous ORM  
**Orjson:** The fastest Python JSON library  
**Uvicorn:** A lightweight and efficient Web server framework developed based on asyncio  
**Pydantic:** Python type hints, data validation, and settings management  
**Bcrypt:** User information encryption  
**docker:** Service environment construction  
**docker-compose:** Rapid service environment construction  

## Project Structure

```
➜  fastapi_example git:(master) ✗ tree -I '*.pyc|*.log|*__pycache__*|*deploy*'.
.
├── Dockerfile                  docker deployment file
├── README.md
├── apps                        apps directory
│   ├── __init__.py
│   ├── admin                   Admin backend interfaces
│   │   ├── __init__.py
│   │   └── admin.py
│   └── api                     API interfaces
│       ├── __init__.py
│       └── v1                  API v1 routing
│           ├── __init__.py
│           └── healthz.py      Health check
├── conf                        Configuration files directory
│   ├── __init__.py
│   └── config
│       ├── __init__.py         Load configuration
│       └── base.py             Base configuration
├── docker-compose.yml
├── gunicorn_conf.py            gunicorn configuration
├── logs                        log folder
├── main.py                     Program entry point
├── models                      Database models
│   ├── __init__.py             Model base class
│   ├── admin.py
│   └── migrate.py            
├── requirements.txt            Project python dependencies
├── schemas                     open API schemas interface request parameters
│   ├── __init__.py
│   └── admin.py
├── tests                       Test cases
│   └── __init__.py
├── update.sh                   Update script
└── utils                      
    ├── __init__.py
    ├── depends                 Request dependency handling
    │   ├── __init__.py
    │   ├── authentication.py   User authentication
    │   └── rbac.py             Interface permission check
    ├── exception.py            Exception handling
    ├── middleware              Middleware
    │   └── __init__.py
    │   └── log.py              log processing middleware
    ├── response.py             Unified return encapsulation
    └── tools                   Common tools
        ├── __init__.py
        ├── bitmap.py           Bitmap related operations
        ├── config.py           Config loading related operations
        ├── dot_dict.py         Provides dot access pattern for dictionaries
        ├── fields.py           Database fields related operations
        ├── paginator.py        Pagination related operations
        └── redis.py            redis connection pool related operations

14 directories, 38 files

```


## Project Startup

### docker

    1. Execute `echo "CONF_MODULE=base" > .env`
    2. Configure redis connection: `echo "REDIS_URI=redis://xxx" > .env` 
    3. `docker-compose build`
    4. `docker-compose up -d`
    5. `docker exec -i -t fastapi_example bash`
    6. `python models/migrate.py` 
    
### Local

    1. Execute `echo "from .base import *" > conf/config/local.py`
    2. Add your configuration to `conf/config/local.py`. Note: You need to configure the redis connection address.

### Test Environment

    1. Execute `echo "from .base import *" > conf/config/test.py` 
    2. Add your configuration to `conf/config/test.py`. Note: You need to configure the redis connection address.
    3. Execute `echo "CONF_MODULE=test" > .env`
    4. `docker-compose build` 
    5. `docker-compose up -d` 
    
### Initialize Database

    1. Find the `models/migrate.py` file and modify the default admin account password.
    2. Execute the `models/migrate.py` file using python.
    
### OpenAPI Address

    1. http://0.0.0.0:8000/docs

### Redoc Address

    1. http://0.0.0.0:8000/redoc
