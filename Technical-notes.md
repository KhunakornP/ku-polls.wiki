## Some notes I have gathered during the development of ku-polls


The user_logged_in signal in django in addition to the request parameter also supplies a user parameter 

At first I didnt understand why this was necessary after all the request parameter is a HttpRequest object\
which has a user attribute. However when running the Authentication test I found a peculiar error.
```
    logger.info(f"Login: {request.user} from IP: {client_ip}")
AttributeError: 'HttpRequest' object has no attribute 'user'
```
After some research it would seem that client.login() is handled by the django test client which does not interact with middleware 
including the authentication middleware unlike during regular deployment therefore the user parameter must be used instead.


A minor note on virtual envs


The commands for creating a vir env in git bash is a bit different than in windows command line
```
$ python -m venv <venv name>
$ cd <Venv name>/
$ source ./Scripts/activate # requires you to add source
$ deactivate
```