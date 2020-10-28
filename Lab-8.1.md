To Use John the Ripper to get passwords from /etc/passwd, you need: /etc/passwd and /etc/shadow.

Once you get those, run sudo unshadow /etc/passwd /etc/shadow > name_of_file_to_be_created

After that run sudo john name_of_file_to_be_created

To show the cracked passwords, run sudo john --show name_of_file_to_be_created