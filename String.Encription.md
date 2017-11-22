## <a name="l60"></a> :red_circle: *Type* Extensions.String.Encription.Hasher

Provides methods for string hashing


***
## <a name="l61"></a> :red_circle: *Type* Extensions.String.Encription.Hasher.eHashType

Supported hash algorithms


***
#### <a name="l62"></a> :small_red_triangle: *Field* Extensions.String.Encription.Hasher.eHashType.SHA1

https://www.howtogeek.com/238705/what-is-sha-1-and-why-will-retiring-it-kick-thousands-off-the-internet/


***
### <a name="l63"></a> :small_blue_diamond: *Method* Extensions.String.Encription.Hasher.ComputeHash(System.String,Extensions.String.Encription.Hasher.eHashType)

Computes the hash of the string using a specified hash algorithm



Param | Description
--- | ---
input | The string to hash
hashType | The hash algorithm to use

**Returns:** The resulting hash or an empty string on error

***
## <a name="l64"></a> :red_circle: *Type* Extensions.String.Encription.StringEncrypt

Provides methods for string encryption/decryption


***
### <a name="l65"></a> :small_blue_diamond: *Method* Extensions.String.Encription.StringEncrypt.Encrypt(System.String,System.String)

Encrypts a string using the supplied key. Encoding is done using RSA encryption.



Param | Description
--- | ---
stringToEncrypt | String that must be encrypted.
key | EncryptionKey.

**Returns:** A string representing a byte array separated by a minus sign.


Exception | Description
--- | ---
`System.ArgumentException` | Occurs when stringToEncrypt or key is null or empty.

***
### <a name="l66"></a> :small_blue_diamond: *Method* Extensions.String.Encription.StringEncrypt.Decrypt(System.String,System.String)

Decrypts a string using the supplied key. Decoding is done using RSA encryption.



Param | Description
--- | ---
key | DecryptionKey.

**Returns:** The decrypted string or null if decryption failed.


Param | Description
--- | ---
stringToDecrypt |


Exception | Description
--- | ---
`System.ArgumentException` | Occurs when stringToDecrypt or key is null or empty.

***