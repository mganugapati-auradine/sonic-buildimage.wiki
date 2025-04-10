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