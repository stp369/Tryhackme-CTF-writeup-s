
# The Coat Check – IDOR (Insecure Direct Object Reference)
![](images/1.png)
## 1. Introduction

In this task, we learn about **IDOR (Insecure Direct Object Reference)**, a type of Broken Access Control vulnerability.

IDOR occurs when a web application allows users to access another user's private information by modifying an object reference, such as a user ID, in the URL.

For example, a website might use the following URL:

```http
http://10.48.156.210/account.php?user_id=54
```

Here, `user_id=54` identifies the account that the application should display.

If the application does not verify whether the logged-in user has permission to access that account, an attacker may be able to access other users' information by changing the ID.

## 2. Logging In

First, we access the Wareville Gazette Subscriber Portal and log in using the provided credentials.

**Credentials:**

```text
Username: mcskidy
Password: h0meAl0me2026
```
![](images/2.png)
After successful authentication, we are redirected to McSkidy's account page.

The page displays personal information such as:

- Subscriber name
- Subscription details
- Address
- Private account notes

## 3. Identifying the IDOR Vulnerability

After logging in, we inspect the browser's address bar.

We find the following URL:

```http
http://10.48.156.210/account.php?user_id=54
```

The important part is:

```text
user_id=54
```
![](images/3.png)
Here:
- `user_id` is the parameter name.
- `54` is the account ID.

This indicates that the application uses the user ID parameter to determine which account information to display.

## 4. Exploiting the IDOR Vulnerability

To test for IDOR, we modify the account ID in the URL.

Original URL:

```http
http://10.48.156.210/account.php?user_id=54
```

Modified URL:

```http
http://10.48.156.210/account.php?user_id=53
```

After pressing Enter, another subscriber's account information is displayed.

This confirms that the application allows us to access another user's account without properly checking authorization.

No password cracking or special exploitation tools are required. Simply changing the ID in the URL is enough.

## 5. Account Enumeration

Next, we try different account IDs to identify other subscriber accounts.

This process is called **enumeration**.

The task instructs us to access the account with ID `1`, which belongs to the Gazette's Head of Security.

We modify the URL:

```http
http://10.48.156.210/account.php?user_id=1
```
![](images/4.png)

After loading the page, we inspect the account notes section.

The Head of Security's account notes contain the required TryHackMe flag.

**Flag:**

```text
THM{YOUR_FLAG_HERE}
```
![](images/5.png)
Replace the placeholder with the exact flag displayed in your account notes.

## 6. Why Did This Vulnerability Work?

The application performs authentication but does not properly enforce authorization.

There are two important security concepts:

**Authentication:**
- Verifies who the user is.
- Usually performed through a username and password.

**Authorization:**
- Verifies what resources the authenticated user is allowed to access.
- Must be checked whenever a protected resource is requested.

In this scenario, the website checks whether the user is logged in but fails to verify whether the requested account belongs to that user.

As a result, changing the `user_id` parameter allows access to other subscribers' private information.

## 7. Conclusion

In this task, we learned how an IDOR vulnerability can expose sensitive user information.

We discovered that modifying the `user_id` parameter in the URL allowed us to access other subscribers' accounts, including the Head of Security's account.

**Key Takeaways:**
- IDOR is a Broken Access Control vulnerability.
- URL parameters can contain direct object references.
- Authentication does not automatically mean authorization.
- Applications must verify resource ownership and permissions on the server side.
- Predictable IDs can make account enumeration easier.

**Security Recommendation:**

Developers should implement proper server-side authorization checks for every request and ensure users can access only the resources they are permitted to view.
