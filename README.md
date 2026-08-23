# Conditional Access Location and Session Controls

## Microsoft Entra ID Identity Security

A hands-on Microsoft lab demonstrating location-based access restrictions, MFA enforcement and session reauthentication controls.

> **Lab environment:** This project was completed independently in a personal Microsoft lab. All identities, devices and configuration details are lab data.

## Project Summary

| Area | Implementation |
|---|---|
| Business requirement | Reduce access risk from unexpected locations and long-lived sessions |
| Identity platform | Microsoft Entra ID |
| Location control | Australia trusted-region scenario |
| Session control | One-hour sign-in frequency |
| Validation | VPN testing and Entra sign-in logs |

## Architecture

```mermaid
flowchart TD
    A["User sign-in"] --> B["Entra Conditional Access"]
    B --> C{"Location allowed?"}
    C -->|No| D["Access blocked"]
    C -->|Yes| E["MFA required"]
    E --> F["Cloud application"]
    F --> G["Reauthenticate after session limit"]
```

## Scenario

A valid account can still present risk when used from an unexpected location or through a long-running session. This project tested how Conditional Access could apply location, MFA and sign-in-frequency controls.

## What I Implemented

### Location Control

- Created a named location representing the trusted-region scenario
- Configured a Conditional Access policy to block sign-ins outside Australia
- Used a VPN with a US endpoint to simulate external access
- Correlated the VPN address with Entra sign-in logs

### Session and Authentication Control

- Required MFA as a grant control
- Configured a one-hour sign-in frequency
- Tested reauthentication after the configured interval
- Reviewed policy evaluation and authentication timestamps

## Validation Results

| Test | Expected result | Observed result |
|---|---|---|
| Sign in from Australia scenario | Location condition permits policy progression | Allowed after required controls |
| Sign in through US VPN endpoint | Location policy blocks access | Access blocked |
| Continue session beyond configured frequency | User must authenticate again | Reauthentication required |
| Review sign-in logs | Location and policy decisions are recorded | Results confirmed |

## Outcome

The lab validated that Entra Conditional Access could block the simulated overseas sign-in, require MFA and enforce periodic reauthentication through session controls.

## Skills Demonstrated

- Microsoft Entra ID
- Conditional Access
- Named locations
- MFA
- Sign-in frequency
- Session controls
- VPN-based testing
- Sign-in log analysis

## Technical Documentation

[View the full technical documentation (PDF)](https://github.com/guyleonchen/Conditional-Access-Location-Session-Control/blob/main/Lab11%20Conditional%20Access%20(Location%20Control%20and%20Session%20Control).pdf)

---

[Return to Guy Cheneval's GitHub profile](https://github.com/guyleonchen)
