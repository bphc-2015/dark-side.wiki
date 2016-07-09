# Dark Side
## Encryption Implementation and Logic

### How we store the data?
We store the data using a unspecified encryption algorithm salted and hashed. The process will be one-way hence it will be impossible to decrypt the data.  

We implement the mirror salt approach. Where the salt of password is the username and the salt of username is the password. Our method holds out strong only if the password of the user is **strong** and **unique** and the username of the user is **long** and **unique**.  

Thus to break the encryption or bruteforce it one needs to know the username and password of the user. This also means that the developers and the maintainers of the database cannot view the user records since they are in an unreadable text or hashed text.

### Advantages
- Quick and Easy to implement encryption algorithm
- Unreadable by the maintainers of the site.

### Disadvantages
- Encryption Breaks if the username or password are too generic and simple