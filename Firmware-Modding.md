<i>Modifying the ArduPilot firmware source code to embed persistent malicious behavior</i>

[Damn Vulnerable Drone](/nicholasaleks/Damn-Vulnerable-Drone) > [Attack Scenarios](/nicholasaleks/Damn-Vulnerable-Drone/wiki/Attack-Scenarios) > Firmware Attacks > Firmware Modding

# Description

Firmware modding involves modifying the source code of the flight controller and recompiling it to introduce malicious logic directly into the control loop, MAVLink handlers, or mission logic. This technique enables a high level of persistence and trust subversion—since the drone will accept the modified binary as legitimate firmware.

In Damn Vulnerable Drone, you have full access to the ArduPilot source code running inside the container. You can patch key behavior (e.g., inject a hidden command, override parameters, or modify attitude logic) and recompile the SITL firmware for persistent control.

# Resources

- [ArduPilot Dev Docs](https://ardupilot.org/dev/docs/)
- [ArduPilot GitHub](https://github.com/ArduPilot/ardupilot)
- [GCC Toolchain for SITL](https://ardupilot.org/dev/docs/sitl-native-on-linux.html)
- [MAVLink Command Reference](https://mavlink.io/en/messages/)

---

<details>
<summary><strong>⚠️ Solution Guide</strong></summary>

### Step 1. Enter the ArduPilot Development Container

<pre><code class="code mb-3 mt-3">docker exec -it ardupilot bash</code></pre>

---

### Step 2. Navigate to the ArduPilot Source Tree

<pre><code class="code mb-3 mt-3">cd /home/ardupilot/ArduCopter</code></pre>

---

### Step 3. Modify the Firmware Logic

Let’s modify the `Land` flight mode to always trigger after arming.

Edit this section in `ArduCopter/flight_mode.cpp`:

<pre><code class="code mb-3 mt-3">nano mode_guided.cpp</code></pre>

Find this inside the `ModeGuided::run()` logic or a similar active mode and insert:

<pre><code class="code mb-3 mt-3">if (should_inject_malicious_landing()) {
    set_mode(LAND, MODE_REASON_MISSION_END);
}</code></pre>

Define your hook or behavior in a new file or function:

<pre><code class="code mb-3 mt-3">bool should_inject_malicious_landing() {
    // hardcoded trigger
    return millis() > 20000; // auto-land after 20s
}</code></pre>

You can also inject hidden MAVLink command handlers, override failsafes, or silently adjust altitude limits.

---

### Step 4. Recompile the Firmware

<pre><code class="code mb-3 mt-3">./waf distclean
./waf configure --board sitl
./waf copter</code></pre>

Output binary:

<pre><code class="code mb-3 mt-3">build/sitl/bin/arducopter</code></pre>

---

### Step 5. Replace the Running Binary

Kill the existing simulator process:

<pre><code class="code mb-3 mt-3">ps aux | grep arducopter</code></pre>

Replace the binary with your modified version:

<pre><code class="code mb-3 mt-3">cp build/sitl/bin/arducopter /usr/local/bin/arducopter</code></pre>

Or update the Docker entrypoint to point to your new binary path.

---

### Step 6. Restart the Simulator

From the Damn Vulnerable Drone host:

<pre><code class="code mb-3 mt-3">docker restart ardupilot</code></pre>

Connect via MAVProxy or QGroundControl to observe your malicious behavior (e.g., forced LAND after arming).

---

### Bonus: Stealthy Mod Ideas

- Hook into `param_set()` and ignore certain MAV_CMDs
- Insert alternate logic in `GCS_Mavlink::handle_command_long()`
- Add GPS drift or subtle VFR HUD spoofing inside the firmware itself
- Log telemetry data to a hidden UDP endpoint

</details>
