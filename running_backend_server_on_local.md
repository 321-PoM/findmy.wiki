<!-- # Running the backend server on your local machine

> When developing, it can be beneficial to operate the Unofficial Transcript Generator (UTG) server locally. 
> Meanwhile, consider utilizing the existing PostgreSQL database housed on the Oracle Cloud Virtual Machine to avoid too much overhead.

## Setting Up and Running the UTG Server Locally

### Requirements
- Python 3.11
- PIP
- Credentials
    - Reach out to Junsu. Credentials will be shared in `.env` file.
- Proper Github repo privilege.

### Installation
1. Clone the [repo](https://github.com/anjjunsu/unofficial-transcript-generator.git)
2. Setup virtual environment (optional, but highly recommended): While not strictly necessary, it is much more convenient to create a virtual environment in terms of management. This can be done with tools such as [venv](https://docs.python.org/3/library/venv.html), or third-party tools like [anaconda](https://docs.anaconda.com/free/anaconda/install/index.html).
    - Recommending setting up a virtual environment on `{Your path to repo}/backend/utg` to prevent easier git ignore management.
    - If you choose to use another path, make sure to update `.gitignore` accordingly.
3. Replace shared `.env` file with `{Your path to repo}/backend/.env.example`
4. Install the required Python packages. Go to `{Your path to repo}/backend`, and run `pip install -r requirements.txt`

### Running the server
1. Run `run.py` file
    - $ `python {Your path to repo}/backend/run.py`
    - If you encounter a 'ModuleNotFoundError: No module named 'uvicorn' error, it means that some packages may not have been successfully installed when you ran 'pip install -r requirements.txt. So Install postgresql by typing `brew install postgresql@14`


### Verification
- ~Check if the `Uvicorn` is running on port 8000~
    > Please note: While using web server implementation such as `Uvicorn` is a good practice, you can simply run Python script for dev purposes. Junsu will take care of the operations part.
- Check if the server running properly by checking your processes (e.g. `ps` in Unix-based OS).
    - `ps aux | grep uvicorn`: This command is used to check if a process with the name ‘uvicorn’ is currently running on your system. 
         - `ps aux` lists all the currently running processes. 
         - `grep uvicorn` filters the output to only show lines that include ‘uvicorn’. 
    - `uvicorn src.main:app` : This command is used to start an ASGI application using Uvicorn. 
         - `uvicorn` is the command to start the Uvicorn server. 
         - `src.main:app` specifies the application to run. It should be in the format `<module>:<attribute>`. In this case, `src.main` is the module (Python file), and `app` is the attribute (FastAPI application instance).
- Check connection with the database
    - You can send test API requests using a connection string
    - Or open the frontend page and see if 'Total student money saved' is properly displayed.
        - Refer [How to run frontend app on your local machine](https://github.com/anjjunsu/unofficial-transcript-generator/wiki/running_frontend_on_local)
        - 'Total student money saved' is read from our database every time we open a new frontend web page. Hence, we can assume the read operation is successful if we can see 'Total student money saved'

## TODO
- VM setup
- Network configuration
- Access control

These are pure pain.
I should write wikis for this.

Contact Junsu if there are any issues. -->
