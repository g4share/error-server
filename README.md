## 🧱 Simple Nginx Error Pages Server

### 🚀 How to Start

```bash
# 1. Build the Docker image
docker build -t error-server .

# 2. Run the container
docker run -d --name error-pages -p 80:80 error-server
```

### 🌐 Access

After the container starts, open in your browser:

```
http://localhost/
http://localhost/404
http://localhost/502
```


If you want to use a custom hostname locally, add it to your `/etc/hosts` file:
```
127.0.0.1   domain.com
```

---

That’s it — this will serve:
- `index.html` if present
- `404.html` for missing pages
- `502.html` for gateway errors
