# Overall hardware decisions
## Choice of FriendlyARM NanoPi Fire3 SBC
Primarily because it is cheap, small, low power and has significant processing performance gains over Raspberry Pi that are suited to the IoT applications:
- Low cost
- Gigabit Ethernet for protocol soak tests at scale
- 8 core 1.4GHz to run multiple emulators providing high parameter per second update rates with high capacity protocol handling
It is a little short on RAM, but ok to compromise on this for cost for first round of experimentation
## Cooling
120mm quiet fan to force air through case.
## Parts List

| Qty | Part Description      | Supplier    | Cost AUD exc shipping |
------|-----------------------|-------------|-----------------------|
| 6   | NanoPi Fire 3 LTS SBC | FriendlyARM |          ~$300.00 AUD |
