### General
Indentation is done with 4 spaces

File names are in the format File_Name.py 

Lines cannot contain more than 80 characters

### Variable Naming
```py
#Classes
Class ClassName():

#Variables
variable_name = 1

#Functions and statements
def function_name(first_parameter):
    if first_parameter < 0:
        print 'hi'
    elif first_param < 5:
        print 'also hi'
    else:
        print 'No greeting because your number was offensive to me'
    return
```

### Sample Code
```py
    assert user_email is not None and password is not None
    try:
        user = self.auth.get_user_by_password(
                user_email, password, remember=True, save_session=True)
        user_dict = { 'token': user['token'],
                     'city': user.city,
                     'province': user.province }
        self.response.out.write(json.dumps(user_dict))
        self.response.set_status(success)

    except (InvalidAuthIdError, InvalidPasswordError) as e:
        logging.info('Sign-in failed for user %s because of %s',
                     user_email, type(e))
        error = json.dumps({not_authorized["error"]})
        self.response.write(error)
        self.response.set_status(not_authorized['status'])
```




