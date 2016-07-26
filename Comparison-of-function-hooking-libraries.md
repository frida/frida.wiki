|                             |    Frida    | CydiaSubstrate |   Substitute   |   EasyHook  |   diStormX   |
|----------------------------:|:-----------:|:--------------:|:--------------:|:-----------:|:------------:|
| Open Source                 |      ✓      |        ✗       |        ✓       |      ✓      |      ✓       |
| Windows                     |      ✓      |        ✗       |        ✗       |      ✓      |      ✓       |
| Mac                         |      ✓      |        ✗       |        ✓       |      ✗      |      ✗       |
| Linux                       |      ✓      |        ✗       |        ✗       |      ✗      |      ✗       |
| iOS                         |      ✓      |        ✓       |        ✓       |      ✗      |      ✗       |
| Android                     |      ✓      |        ✓       |        ✗       |      ✗      |      ✗       |
| QNX                         |      ✓      |        ✗       |        ✗       |      ✗      |      ✗       |
| x86-32                      |      ✓      |        ✓       |        ✓       |      ✓      |      ✓       |
| x86-64                      |      ✓      |        ✗       |        ✓       |      ✓      |      ✓       |
| arm                         |      ✓      |        ✓       |        ✓       |      ✗      |      ✗       |
| arm64                       |      ✓      |        ✓       |        ✓       |      ✗      |      ✗       |
| MIPS                        |      ✓      |        ✗       |        ✗       |      ✗      |      ✗       |
| Language bindings           |      ✓      |        ✗       |        ✗       |      ✗      |      ✗       |
| Instruction-level probes    |      ✓      |        ✗       |        ✗       |      ✗      |      ✗       |
| Calling convention agnostic |      ✓      |        ✗       |        ✗       |      ✗      |      ✗       |
| Before/after hooks          |      ✓      |        ✗       |        ✗       |      ✗      |      ✗       |
| Transactional (batching)    |      ✓      |        ✗       |        ✓       |      ✗      |      ✓       |
| Intelligent relocation¹     |      ✓      |        ✗       |        ✗       |      ✗      |      ✗       |
| Tiny functions (code caves) |      ✓      |        ✗       |        ✗       |      ✗      |      ✗       |
| Rollback                    |      ✓      |        ✗       |        ✗       |      ✓      |      ✓       |

¹ This means for example detecting that an instruction further downstream jumps back up, and taking care to not overwrite beyond that point. Another example is to avoid overwriting beyond `CALL` instructions as another thread might have its return address on its stack and will return there later.