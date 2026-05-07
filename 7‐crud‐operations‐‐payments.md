<html><head></head><body><h1>Venue CRUD — DoD Verification Steps</h1>
<h2>Prerequisites</h2>
<ul>
<li>Server is running: <code>php artisan serve</code></li>
<li>Database is migrated: <code>php artisan migrate</code></li>
</ul>
<hr>
<h2>Step 1 — Register an Admin user</h2>
<pre><code class="language-bash">curl -s -X POST http://localhost:8000/api/v1/register \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"name":"Admin","email":"admin@eventy.com","password":"password123","password_confirmation":"password123","role":"admin"}'
</code></pre>
<p>✅ Expected: <code>{"token":"...","user":{"role":"admin",...}}</code></p>
<hr>
<h2>Step 2 — Login and get a token</h2>
<pre><code class="language-bash">curl -s -X POST http://localhost:8000/api/v1/login \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"email":"admin@eventy.com","password":"password123"}'
</code></pre>
<p>✅ Expected: <code>{"token":"6|vcWMrZv49...","user":{...}}</code></p>
<hr>
<h2>Step 3 — Save the token</h2>
<pre><code class="language-bash">ADMIN_TOKEN="6|vcWMrZv49CTL3eEe5xhW1xJJZ9Y2onxhGJX3xRz0b9105960"
echo $ADMIN_TOKEN
</code></pre>