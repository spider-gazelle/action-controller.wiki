Verifying the cookie

```crystal
require "openssl"

# Rails cookie config
salt = "signed encrypted cookie"
iterations = 1000
key_size = 64
digest_algorithm = OpenSSL::Algorithm::SHA1

# Application config
secret = "543fb68b2d592546583b1b982fb99381bad5c6fc7784fa0e95631413440cd4b854d795e5f3cc7069de53f9193c4c599f56615f01e74231b8ff4d31aa851398cc"

# Example Rails Cookie (4+ signed and encrypted)
cookie = "ajcxdGdscHJuRytvdDk2azN0L3Z0ZHludTh0NDg3VkNwYTZRcjA2T3MxUTZDbmJXc0NWc2RWeXJiSlU0V3Q4My0tUFJsVzZBZGV0YXI3bUlVWUs2REEydz09--8f206ffc3a9e2a04b5696a1f7137e5686e7ac3d0"

# Rails adjusts the secret
adjusted_secret = OpenSSL::PKCS5.pbkdf2_hmac_sha1(secret, salt, iterations, key_size)

# Validate the cookie
data, digest = cookie.split("--")
check_digest = OpenSSL::HMAC.hexdigest(digest_algorithm, adjusted_secret, data)
valid = check_digest == digest

```