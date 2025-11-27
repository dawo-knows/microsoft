# Standard Operating Procedure (SOP)

## Conditional Access Policies in Microsoft Entra ID

### ✅ SOP 1: Skip MFA for Trusted Devices (OR Logic)
**Goal:** MFA is required unless the device is **compliant OR hybrid-joined**.

#### Steps
1. Navigate to: `Microsoft Entra Admin Center → Protection → Conditional Access → Policies → + New policy`.
2. Name the policy: `Skip MFA for Trusted Devices`.
3. Assignments:
   - Users or agents: Select specific users/groups (e.g., developers).
   - Target resources: Choose **All resources (formerly All cloud apps)** or specific apps.
4. Conditions:
   - Filter for devices:
     - Configure → **Yes**
     - Devices matching the rule → **Include filtered devices in policy**
     - Add expressions:
       ```
       isCompliant Equals True
       OR
       TrustType Equals Microsoft Entra hybrid joined
       ```
     - Rule syntax auto-generates:
       ```
       device.isCompliant -eq True -or device.trustType -eq "ServerAD"
       ```
5. Access controls → Grant:
   - Select **Grant access**.
   - Check:
     - Require multifactor authentication
     - Require device to be marked as compliant
   - At the bottom, choose: **Require one of the selected controls**.
6. Enable policy:
   - Set to **On** (or **Report-only** for testing).
   - Click **Create**.

**Result:** MFA is skipped if the device is compliant OR hybrid-joined.

---

### ✅ SOP 2: Skip MFA Altogether
**Goal:** No MFA enforcement for selected users or all users.

#### Steps
1. Navigate to: `Microsoft Entra Admin Center → Protection → Conditional Access → Policies → + New policy`.
2. Name the policy: `Disable MFA`.
3. Assignments:
   - Users or agents: Select **All users** (or specific users).
   - Target resources: Choose **All resources**.
4. Conditions: Leave defaults (no filters).
5. Access controls → Grant:
   - Select **Grant access**.
   - Do **not** select MFA or compliance controls.
6. Enable policy:
   - Set to **On**.
   - Click **Create**.

**Result:** MFA is completely bypassed for included users.

---

### ⚠ Security Warning
- Skipping MFA for all users is **high-risk**.
- Best practice:
  - Exclude admin accounts.
  - Use Named Locations for trusted IPs.
  - Consider Authentication Strengths or Passwordless sign-in instead.

---

### ✅ Why OR is better for trusted devices
- **OR** = More flexible (either compliance OR hybrid join is enough).
- **AND** = Stricter (must meet both conditions).

