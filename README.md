# 🔐 Username enumeration via different responses

## 📌 Lab Details
- **Platform:** PortSwigger Web Security Academy
- **Lab:** Username enumeration via different responses
- **Difficulty:** Apprentice
- **Category:** Authentication Vulnerabiities

---

## 🧠 Concept

Authentication vulnerability occurs usually when people often keep similar usernames and passwords for their accounts that can be guessed easily, hackers can collect such patterns and combine them as wordlists. These wordlists then can be used to brute force all the possible combinations for logging into accounts (as done by Burp Suite in this lab).

---

## 🔍 Observations

- Observation : When we do a sniper attack on one of our fields (e.g. username) while keeping the other a static value, in Burp Suite response table, we can see for some of the responses then response time is different, usually longer than others.
- Key difference or behavior that indicates vulnerability: Then different resposne time behaviour can lead to the sequence of checks that the server does before sending back the GET request to us, that means if one of our fields is correct then the server will take sightly more time (checking of the next field). In this way we can guess the correct values of both fields seperately.

---

## ⚙️ Exploitation Steps

1. Opened the target application.
2. Intercepted request using Burp Suite.
3. Sent request to Intruder.
4. Performed Snimer attack on the fields, first for username and then for password.
5. Identified the difference in response times and obtained the correct values.
6. Executed the login via those values.
7. Successfully solved the lab.

---

## 💣 Payloads Used
- For username : [Candidate usernames](https://portswigger.net/web-security/authentication/auth-lab-usernames)
- For password : [Candidate passwords](https://portswigger.net/web-security/authentication/auth-lab-passwords)


---

## 🛠 Tools Used

- Burp Suite
- Chrome Browser

---

## 🎯 Key Learnings and 🛡 Prevention

- Always use a combination of various numbers, special characters and letters for passwords atleast.
- While coding the server, add same error messages for all fields, same response code for all fields and try to perfrom a password check all times (even if user don't exist) for similar response times. 

---

## ✅ Conclusion

This lab showed how inconsistent authentication responses can leak critical information like valid usernames. By exploiting response timing differences using Burp Suite, I was able to enumerate credentials and successfully log in. It reinforces the need for uniform responses and secure authentication design in real-world applications.

---
