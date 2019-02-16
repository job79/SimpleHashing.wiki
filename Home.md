### Welcome to the SimpleHashing wiki!
First download the [nuget package](https://www.nuget.org/packages/SimpleHashing) and add the namespace "SimpleHashing".

### Getting started
Example of generating a hash with the input "12345":
```cs
string Hash = PBKDF2.Hash("12345");
```

Example of verifying a generated hash:
```cs
string Hash = PBKDF2.Hash("12345");
bool Equals = PBKDF2.Verify(Hash, "12345");//true
bool Equals = PBKDF2.Verify(Hash, "54321");//false
```
### More advanced
Specify the Iterations of PBKDF2(Default = 50000).
Iterations need to be the same when using Verify and Hash,
else the output will be different and Verify will return false.
```cs
string Hash = PBKDF2.Hash("12345", 30000);
bool Equals = PBKDF2.Verify(Hash, "12345", 30000);
//Iterations need to be the same, or Verify will return false.
```

Specify the length of the hash(Default = 32).
This will not be the length of the output.
The length of the output will be: 16 + length of hash.
Those 16 bytes are used to store the random generated salt.
```cs
string Hash = PBKDF2.Hash(Input, Length: 60);
string Hash2 = PBKDF2.Hash(Input, 3000, 60);//With Iterations 
bool Equals = PBKDF2.Verify(Hash, Input);//Verify will automaticly detect the length
```

### Example of hashing a byte[]
Works the same as hashing a string, but now the input and output is a byte[].
```cs
byte[] Input = Encoding.UTF8.GetBytes("12345");

byte[] Hash = PBKDF2.Hash(Input);
bool Equals = PBKDF2.Verify(Hash, Input);
```

### Overloads of all functions
Overloads of the Hash function:
```cs
static string Hash(string Input, int Iterations = 50000, int Length = 32)
static byte[] Hash(byte[] Input, int Iterations = 50000, int Length = 32)
```
Overloads of the Verify function:
```cs
static bool Verify(string HashedInput, string Input, int Iterations = 50000)
static bool Verify(byte[] HashedInput, byte[] Input, int Iterations = 50000)
```
