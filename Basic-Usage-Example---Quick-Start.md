# Hasher
Creates Hashes using the **.NET Cryptography Api**. This is a _Facade _class using the Defaults or you can customize it by passing in a custom **Hasher Algorithm** object. 

**Hasher **is a high level wrapper that makes hashing almost anything very quick, easy to read and debug.

```C#
// Create the default Hasher SHA256 & example of user defined algorithm 
// ( You can use all the .Net Cryptography Hashers or write your own custom hashers)
Hasher sha256 = new Hasher();
Hasher sha512 = new Hasher(SHA512.Create());

// Create Hashes that return a hexidecimal string fingerprint (Ex. a091c02972cf73649dcb7ef912ef9ee40071ced5b36cfccb0960e8fa2db3cb5a)
string hashString = sha256.Hash(message);
string hashBytes = sha256.Hash(new byte[] { 1, 2, 3 });
string hashStream = sha256.Hash(File.OpenRead(fileName));
string hashFile = sha256.HashFile(message);
string hashMulti = sha256.MultiHash(message, 1000); // 1000 iterations

// Create Hashes that return a byte array of the hash signature
byte[] hashedBytes = sha256.HashToBytes(new byte[] { 1, 2, 3 });
byte[] hashedFileStream = sha256.HashToBytes(File.OpenRead(fileName));
byte[] hashedString = sha256.HashToBytes(message);
			
// Takes approx 500ms ideal for adding complexity
string hashSecure = sha256.SecureHash(message,500); 

// Hashes every file in a directory and return a single hash
string hashFullDirectory = sha256.HashDirectoryTree(directoryRoot);

// Compares 2 diretories for Equality based on all file contents in directory
bool match = sha256.CompareDirectoryHashSignatures(directoryRoot, directoryRoot2);
```

# PasswordHasher
Creates Secure Password Hashes using the **.NET Cryptography Api**. The **PasswordHash **method uses a Salt and Pepper that is configured in the options object. When you call the **PasswordCheck **method it will handle building up the Salt & Pepper for you. 

**PasswordHasher **handles all the behind the scenes cryptography & business logic to hash in the salt and check against multiple pepper characters for you. Very clean and simple single line of code makes your application layer easy to read and maintain. 


```C#
// Create password -> SecureString -> CryptpString
string password = "My Passord";
PasswordHasher hasher = new PasswordHasher();
SecureString securePassword = CryptoString.StringToSecureString(password);
CryptoString cryptoPassword = new CryptoString(securePassword);

// Create the Hash
string hash = hasher.PasswordHash(cryptoPassword);

// Check the password against the hash, salt and pepper
bool valid = hasher.PasswordCheck(cryptoPassword, hash);
```