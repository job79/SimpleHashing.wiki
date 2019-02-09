# Hashing strings
First download the nuget package and inport the namespace "SimpleHashing".
Now we can hash a string like this:
```cs
string Hash = PBKDF2.Hash("12345");
```

This will create a hash with the input "12345"
Now we can also verify this hash:
```cs
string Hash = PBKDF2.Hash("12345");
bool HashEquals = PBKDF2.Verify(Hash, "12345");//true
bool HashEquals = PBKDF2.Verify(Hash, "54321");//false```

