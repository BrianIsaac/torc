# Ethics Commitments (Hardcoded as Architecture)

These are not features to be toggled. They are architectural decisions baked into the system:

1. **All conversation content stays on-device.** There is no server, no API call, no telemetry endpoint. The SQLite database lives in the app's private storage directory. This is enforced by the absence of network permissions for the core monitoring service (the INTERNET permission is only used for model updates if the user explicitly opts in).

2. **The protected user knows the agent is active.** A persistent, non-dismissible indicator appears in the device's Settings and notification shade. There is no stealth mode. There will never be a stealth mode.

3. **Guardians see reasoning summaries, not raw transcripts.** The dashboard surfaces patterns and explanations, not verbatim message logs. This protects the child's or elderly user's dignity whilst giving the guardian actionable information.

4. **No action is taken on a single signal.** The system requires pattern convergence — multiple weak signals accumulating over time — before generating an alert. This is the primary mechanism for reducing false positives.

5. **The project explicitly states who should NOT use it.** The SAFETY.md document will state clearly: this tool is not designed for, and should not be used by, abusive partners or parents seeking to control or surveil adults or older teenagers without their knowledge and consent. The transparent-by-design architecture (visible indicator, no stealth mode) is the technical enforcement of this principle.

6. **AGPL-3.0 licence.** Any fork or derivative must also be open source. This prevents the codebase from being closed-sourced and repurposed as commercial stalkerware.
