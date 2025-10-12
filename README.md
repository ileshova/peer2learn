# peer2learn
peer2student/
├── app.py
├── requirements.txt
├── templates/
│   ├── index.html
│   ├── login.html
│   ├── profile.html
flask
gunicorn
<!DOCTYPE html>
<html>
<head><title>Peer2Student</title></head>
<body>
  <h1>Welcome to Peer2Student</h1>
  <a href="/login">Login</a>
</body>
</html>
<!DOCTYPE html>
<html>
<head><title>Login</title></head>
<body>
  <h2>Login</h2>
  <form method="POST">
    <input type="text" name="username" placeholder="Enter your name" required>
    <button type="submit">Submit</button>
  </form>
</body>
</html>
