### Welcome to the SimpleHashing wiki!
First download the [nuget package](https://www.nuget.org/packages/SimpleHashing) and add the namespace "SimpleHashing".

### Getting started
Example of generating a hash with the input "12345":
```cs
string hash = PBKDF2.Hash("12345");
```

Example of verifying a generated hash:
```cs
string hash = PBKDF2.Hash("12345");
bool equals = PBKDF2.Verify(hash, "12345");//true
bool equals2 = PBKDF2.Verify(hash, "54321");//false
```
### More advanced
Specify the Iterations of PBKDF2(Default = 50000).
Iterations need to be the same when using Verify and Hash,
else the output will be different and Verify will return false.
```cs
string hash = PBKDF2.Hash("12345", 30000);
bool equals = PBKDF2.Verify(hash, "12345", 30000);
//Iterations need to be the same, or Verify will return false.
```

Specify the length of the hash(Default = 32).
This will not be the length of the output.
The length of the output will be: 16 + length of hash.
Those 16 bytes are used to store the random generated salt.
```cs
string hash = PBKDF2.Hash(Input, Length: 60);
string hash2 = PBKDF2.Hash(Input, 3000, 60);//With Iterations 
bool equals = PBKDF2.Verify(hash, Input);//Verify will automaticly detect the length
```

### Example of hashing a byte[]
Works the same as hashing a string, but now the input and output is a byte[].
```cs
byte[] input = Encoding.UTF8.GetBytes("12345");

byte[] hash = PBKDF2.Hash(input);
bool equals = PBKDF2.Verify(hash, input);
```

### Overloads of all functions
Overloads of the Hash function:
```cs
static string Hash(string input, int iterations = 50000, int length = 32)
static byte[] Hash(byte[] input, int iterations = 50000, int length = 32)
```
Overloads of the Verify function:
```cs
static bool Verify(string hashedInput, string input, int iterations = 50000)
static bool Verify(byte[] hashedInput, byte[] input, int iterations = 50000)
```
