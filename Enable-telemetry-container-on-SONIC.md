<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Enable Telemetry in SONiC</title>
  <style>
    .copy-btn {
      position: absolute;
      top: 8px;
      right: 8px;
      padding: 4px 10px;
      font-size: 14px;
      background: #007acc;
      color: white;
      border: none;
      border-radius: 4px;
      cursor: pointer;
    }

    .code-container {
      position: relative;
      border: 1px solid #ccc;
      border-radius: 6px;
      padding: 16px;
      background: #f8f8f8;
      font-family: monospace;
      white-space: pre-wrap;
      overflow-x: auto;
    }
  </style>
</head>
<body>

<h2>Enable Telemetry in SONiC</h2>

<div class="code-container" id="telemetry-config">
  <button class="copy-btn" onclick="copyToClipboard()">Copy</button>

Enable Telemetry on Running SONiC (Test)

1. Edit the config:
   sudo nano /etc/sonic/config_db.json

2. Add:
   "FEATURE": {
       "telemetry": {
           "state": "enabled"
       }
   },
   "TELEMETRY": {
       "gnmi": {
           "port": "8080"
       }
   },

3. Validate syntax:
   python3 -m json.tool /etc/sonic/config_db.json

4. Apply config:
   sudo config reload -y

5. Verify:
   docker ps | grep telemetry
   sudo netstat -tulnp | grep 8080

---

Enable Telemetry in SONiC Build

1. Edit build template:
   nano files/build_templates/init_cfg.json.j2

2. Add:
   "FEATURE": {
       "telemetry": {
           "state": "enabled"
       }
   },
   "TELEMETRY": {
       "gnmi": {
           "port": "8080"
       }
   },

3. Build:
   make clean
   make configure PLATFORM=virtual
   make target/sonic-vs.img.gz

4. After boot:
   docker ps | grep telemetry
   sudo netstat -tulnp | grep 8080
</div>

<script>
function copyToClipboard() {
  const text = document.getElementById("telemetry-config").innerText;
  navigator.clipboard.writeText(text).then(() => {
    alert("Copied to clipboard!");
  });
}
</script>

</body>
</html>
