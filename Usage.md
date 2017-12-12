To start the server, the user can run the binary:
```shell
./openPubg/openPubg
```
or run the source code:
```shell
./src/openPubg.py
# or
python3 ./src/openPubg.py
```
Then, the program will redirect the user into a web browser that allows the user to login a Gmail account. The Gmail account that the user login will be the address of the server. If the user has previously used the server on the current machine, the program will automatically login the previous account. The user can simply delete the `.credentials` folder to make the server forget the old account,

#### Commands
After lunching the server, the user will see the openPubg command line interface. There are several commands can be used in the command line:

| Command       | Description                                        |
|---------------|----------------------------------------------------|
|echo [message] |Print the given message                             |
|list           |List all the current running rooms                  |
|send           |Send a short message to given phone number or email |
|info           |Show the info log of the server                     |
