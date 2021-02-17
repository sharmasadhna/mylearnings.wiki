https://www.youtube.com/watch?v=Z3FwixsBE94
http://www.steves-internet-guide.com/ssl-certificates-explained/

3 types of crypto algorithms:
1. SymmKey --> confidentiality, msg can be tempered
2. AsysmmKey --> confidentiality, apps: Digital sign, digital cash, ssh, etc...
3. Hashing  --> Used for integrity, can't be used for confidentiality, authenticity, signatures, ex: MD5 (oldest do not use), SHA2 (availaible in many bits, 224, 256, etc... highest bit more secure), SHA3 (under test)

SymmKey are not secure to send over network, as anyone can sniff them and decrypt message --> Solution AsymmKey

Symmetric -> 1 key for encryption and decryption
1. faster, because same key
2. Use for larger chunk of data, ex: for message exchange during Https
3. ex: AES (most popular), DES (older, less secure)

ASymmetric -> 1 key for enc and other for dec (key pairs) --> priv and pub key concept
1. slow, because processing is more
2. use for less data, ex: ssh, for key exchange in TLS
3. ex: Diffie-Helmann, RSA, DSA

In https:
1. use Asymm to initiate communication, ex: DiffieHelmann (along with CA)
2. generate "symmKey" using "asymmKeys"
3. USe "symmKey" for message exchange  