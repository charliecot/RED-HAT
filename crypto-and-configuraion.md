# Red Hat Linux – Cryptographic Policies and Custom Configuration

## 1. What are cryptographic policies?

Cryptographic policies control which cryptographic algorithms and protocols applications are allowed to use.

They help administrators enforce security rules across supported applications, such as:

- OpenSSH
- OpenSSL
- GnuTLS
- Libreswan

For example, an administrator may want to:
- Disable weak encryption algorithms.
- Disable old TLS versions.
- Prevent the use of weak hashing algorithms.
- Restrict minimum key sizes.
- Enforce stronger cryptographic standards.

Red Hat provides the `update-crypto-policies` command to manage these settings.

## 2. Main crypto-policy configuration locations

| Location | Purpose |
|---|---|
| `/etc/crypto-policies/config` | Stores the currently selected system-wide policy. |
| `/etc/crypto-policies/policies/` | Location for locally created policy definitions. |
| `/etc/crypto-policies/policies/modules/` | Stores custom policy modules (`.pmod`). |
| `/usr/share/crypto-policies/policies/` | Contains predefined policy definitions supplied by the system. |
| `/usr/share/crypto-policies/policies/modules/` | Contains predefined policy modules supplied by the system. |
| `/etc/crypto-policies/back-ends/` | Contains generated backend configurations. |

**Important:** Do not normally edit generated files inside `/etc/crypto-policies/back-ends/` directly. Make changes through the policy system.

## 3. Available predefined policies

Check the current policy:

```bash
update-crypto-policies --show
```

Common policies include:

| Policy | Purpose |
|---|---|
| `DEFAULT` | Normal security settings for general use. |
| `LEGACY` | Allows older algorithms for compatibility. |
| `FUTURE` | Applies stricter security requirements. |
| `FIPS` | Uses settings intended for FIPS-compliant operation. |

Apply a policy:

```bash
sudo update-crypto-policies --set DEFAULT
```

Other examples:

```bash
sudo update-crypto-policies --set FUTURE
sudo update-crypto-policies --set LEGACY
```

FIPS mode requires proper system-level FIPS setup and validation. Selecting the policy alone does not make a system FIPS-compliant.

## 4. Understanding the .pmod file

A `.pmod` file is a custom crypto-policy module.

It allows you to modify a predefined policy without creating an entirely new policy.

For example:

```text
/etc/crypto-policies/policies/modules/DISABLE-SHA1.pmod
```

Inside the file, you define the algorithms or protocols you want to restrict.

### Basic structure

```ini
category = -ALGORITHM
```

The minus (`-`) sign removes an algorithm from the applicable policy category.

The plus (`+`) sign can add an algorithm, where supported.

The exact accepted names and categories depend on the installed crypto-policy version.

## 5. Common configuration categories

These are some of the important categories used in crypto-policy modules.

### A. hash

Controls supported cryptographic hash algorithms.

Example:

```ini
hash = -SHA1
```

This removes SHA-1 from the applicable hash policy.

### B. cipher

Controls symmetric encryption algorithms.

Examples:

```ini
cipher = -3DES
cipher = -RC4
```

These rules exclude the specified ciphers where the relevant backend supports the policy.

### C. mac

Controls Message Authentication Code algorithms.

Example:

```ini
mac = -HMAC-SHA1
```

The exact algorithm identifiers must be checked against the installed policy definitions.

### D. sign

Controls digital signature algorithms.

Example:

```ini
sign = -RSA-SHA1
```

This is an example of the type of restriction that can be applied. Confirm that the identifier is supported by your installed crypto-policy version.

### E. group

Controls cryptographic groups used in key exchange.

Examples may include groups used in Diffie-Hellman or elliptic-curve cryptography.

Use the identifiers supported by your installed policy definitions.

### F. protocol

Controls supported network security protocols.

Example:

```ini
protocol = -TLS1.0
```

This excludes TLS 1.0 where supported by the policy backend.

### G. key exchange and minimum key sizes

Crypto policies can also control key-exchange mechanisms and minimum key sizes.

The exact configuration variables and accepted values differ across policy versions. Inspect the installed policy files rather than guessing a variable name.

## 6. Create a custom module

Example: disable SHA-1 and 3DES.

### Step 1: Create the module directory

```bash
sudo mkdir -p /etc/crypto-policies/policies/modules
```

### Step 2: Create a module

```bash
sudo nano /etc/crypto-policies/policies/modules/RESTRICT-OLD-ALGORITHMS.pmod
```

### Step 3: Add the configuration

```ini
hash = -SHA1
cipher = -3DES
```

Save the file.

### Step 4: Activate the module

```bash
sudo update-crypto-policies --set DEFAULT:RESTRICT-OLD-ALGORITHMS
```

This combines the normal DEFAULT policy with your custom module.

### Step 5: Verify

```bash
update-crypto-policies --show
```

Expected output:

```text
DEFAULT:RESTRICT-OLD-ALGORITHMS
```

## 7. How to combine multiple modules

You can activate more than one module alongside the base policy.

For example:

```bash
sudo update-crypto-policies --set DEFAULT:DISABLE-SHA1:DISABLE-3DES
```

This assumes both modules exist in the policy module directories.

The general syntax is:

```bash
sudo update-crypto-policies --set BASE_POLICY:MODULE1:MODULE2
```

Where:

- `BASE_POLICY` is a predefined policy such as `DEFAULT`.
- `MODULE1` is your first custom module.
- `MODULE2` is your second custom module.

Module names are written without the `.pmod` extension.

## 8. How to import or load a custom module

There is no separate import command for a `.pmod` module.

To make a module available:

1. Create or copy the `.pmod` file into the local modules directory.
2. Use its filename without `.pmod` when activating it.
3. Apply the base policy and module together.

Example:

```bash
sudo cp RESTRICT-OLD-ALGORITHMS.pmod \
/etc/crypto-policies/policies/modules/
```

Activate it:

```bash
sudo update-crypto-policies --set DEFAULT:RESTRICT-OLD-ALGORITHMS
```

Check:

```bash
update-crypto-policies --show
```

**Remember:** The module filename is not the same as the policy name. The module is loaded by referencing its name in the policy selection.

## 9. How to inspect available policy modules

List predefined policies:

```bash
ls /usr/share/crypto-policies/policies/
```

List predefined modules:

```bash
ls /usr/share/crypto-policies/policies/modules/
```

List your own modules:

```bash
ls /etc/crypto-policies/policies/modules/
```

Read a policy file:

```bash
cat /usr/share/crypto-policies/policies/DEFAULT.pol
```

Read a module:

```bash
cat /usr/share/crypto-policies/policies/modules/NAME.pmod
```

The available files and supported categories can vary by Red Hat release.

## 10. How to check whether the policy is applied

Display the selected policy:

```bash
update-crypto-policies --show
```

Check the generated configuration:

```bash
ls -l /etc/crypto-policies/back-ends/
```

Check whether the policy is applied:

```bash
update-crypto-policies --check
```

Some applications may need restarting before they use the new settings. In some cases, a reboot is necessary.

## 11. Return to the original policy

To remove custom modules from the active configuration:

```bash
sudo update-crypto-policies --set DEFAULT
```

This does not delete your `.pmod` files. It simply stops including them in the active policy.

To delete a module permanently:

```bash
sudo rm /etc/crypto-policies/policies/modules/RESTRICT-OLD-ALGORITHMS.pmod
```

Only delete a module after confirming it is no longer needed.

## 12. Important differences between policy files

| File type | Purpose |
|---|---|
| `.pol` | Defines a complete cryptographic policy. |
| `.pmod` | Defines additional rules or modifications to a policy. |
| `/etc/crypto-policies/config` | Records the selected system-wide policy. |
| Backend files | Generated configuration consumed by supported applications. |

## 13. Important security considerations

1. Do not enable weak algorithms just to make an old application work without understanding the risk.
2. Do not edit generated backend files directly.
3. Do not assume every application follows system-wide crypto policies.
4. Verify module syntax and supported algorithm names on your installed system.
5. Restart affected applications when required.
6. Do not confuse selecting the FIPS policy with configuring a complete FIPS-compliant system.

## 14. Useful commands summary

| Command | Purpose |
|---|---|
| `update-crypto-policies --show` | Display the active policy. |
| `update-crypto-policies --check` | Check policy application status. |
| `update-crypto-policies --set DEFAULT` | Apply DEFAULT policy. |
| `update-crypto-policies --set FUTURE` | Apply FUTURE policy. |
| `update-crypto-policies --set DEFAULT:MODULE` | Apply a custom module with DEFAULT. |
| `ls /etc/crypto-policies/policies/modules/` | List local modules. |
| `ls /usr/share/crypto-policies/policies/modules/` | List supplied modules. |

## 15. Practical learning exercise

Create a custom module that excludes SHA-1.

1. Create `DISABLE-SHA1.pmod`.
2. Add `hash = -SHA1`.
3. Activate it using `DEFAULT:DISABLE-SHA1`.
4. Check the active policy.
5. Inspect the generated backend configuration.
6. Return to DEFAULT.

The purpose of this exercise is to understand how Red Hat separates the main policy from custom policy modules.
