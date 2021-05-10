### # steps ->
1. python -m venv venv
1. & X:/.../DjangoRest/venv/Scripts/Activate.ps1
1. d:\documents\git\djangorest\venv\scripts\python.exe -m pip install --upgrade pip
1. pip install -r requirements.txt
1. python manage.py makemigrations
1. python manage.py migrate
1. python manage.py createsuperuser
1. python manage.py runserver
1. Open browser goto - http://localhost:8000/admin/login/?next=/o/applications/ then create application and save client id and secret
1. Then go to - http://127.0.0.1:8000/o/authorize/?response_type=code&client_id=7wFuO3aTJBUfaw7VASSwZcsYUAzhJfcYvrxqSpd7&redirect_uri=http://127.0.0.1:8000/noexist/callback
1. Copy the code from the url
1. Create post call in post man as -
[Token1 Postman](https://drive.google.com/file/d/1JGRM4OiP6AEMZJZjheR2vyv2ZHR0560i/view?usp=sharing),
[Token2 Postman](https://drive.google.com/file/d/1cqHCZ53PdcVg3ATQ96YHrCEYpqxswD_o/view?usp=sharing)
1. Copy the access token and create get call in postman as -
[Users Postman](https://drive.google.com/file/d/1nXTIazzF3JNyTN_p14UWIF0EomXCaT4z/view?usp=sharing)
1. You should get the data only when provided the access token in the headers