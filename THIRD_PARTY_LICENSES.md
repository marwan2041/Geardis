# Third-Party Licenses & Notices (Geardis knob)

**Scope:** This document applies **strictly to BETA firmware versions `v0.0.0` through `v0.x.x` (excluding production `v1.0.0` and later)**.  
**Product:** Geardis knob | **Author:** `marwan2041` | **Contact:** marwan2000@wp.pl

While the proprietary **Geardis knob** application firmware is governed by [`LICENSE.md`](LICENSE.md), compiled BETA firmware binaries incorporate the following open-source third-party libraries:

---

## Summary of Third-Party Libraries

| Library / Package | License | Upstream Source |
|---|---|---|
| **TFT_eSPI** | FreeBSD License (with Adafruit_GFX BSD / Adafruit_ILI9341 MIT lineage) | https://github.com/Bodmer/TFT_eSPI |
| **GNU FreeFont** | GNU GPL v3+ **with Font Exception** | https://www.gnu.org/software/freefont/ |
| **LittleFS** | BSD-3-Clause License | https://github.com/littlefs-project/littlefs |
| **ESP8266 Arduino Core** | GNU Lesser General Public License v2.1 (**LGPL-2.1**) | https://github.com/esp8266/Arduino |
| **lwIP** | Modified BSD License | https://savannah.nongnu.org/projects/lwip/ |
| **BearSSL** *(v0.0.8+)* | MIT License | https://bearssl.org/ |
| **AnimatedGIF** *(v0.0.1 – v0.0.3 only)* | Apache License 2.0 | https://github.com/bitbank2/AnimatedGIF |

---

## 1. TFT_eSPI (FreeBSD License) & Adafruit Lineage (BSD / MIT)

Copyright (c) Bodmer (https://github.com/Bodmer/TFT_eSPI)  
Portions derived from Adafruit Industries libraries (BSD / MIT).

```text
Software License Agreement (FreeBSD License)

Redistribution and use in source and binary forms, with or without modification,
are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.
2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE FOR
ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
(INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON
ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

---

## 2. GNU FreeFont (GPL v3+ with Font Exception)

Copyright (c) Free Software Foundation, Inc. / GNU FreeFont Contributors (https://www.gnu.org/software/freefont/).  
Embedded unaltered under the GNU FreeFont Font Exception:

```text
As a special exception, if you create a document which uses this font, and
embed this font or unaltered portions of this font into the document, this font
does not by itself cause the resulting document to be covered by the GNU
General Public License. This exception does not however invalidate any other
reasons why the document might be covered by the GNU General Public License.
If you modify this font, you may extend this exception to your version of the
font, but you are not obligated to do so. If you do not wish to do so, delete
this exception statement from your version.
```

---

## 3. LittleFS (BSD-3-Clause License)

Copyright (c) 2022, The littlefs authors.  
Copyright (c) 2017, Arm Limited. All rights reserved.

```text
Redistribution and use in source and binary forms, with or without modification,
are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.
2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.
3. Neither the name of the copyright holder nor the names of its contributors
   may be used to endorse or promote products derived from this software without
   specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR
ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
(INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON
ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

---

## 4. ESP8266 Arduino Core (GNU LGPL-2.1)

Copyright (c) Ivan Grokhotkov and ESP8266 Arduino Core Contributors.  
Upstream unmodified source code: https://github.com/esp8266/Arduino  
Full text of GNU Lesser General Public License v2.1: https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html

- The **ESP8266 Arduino Core** package is used **unmodified**.
- Under LGPL-2.1, the proprietary Geardis application remains a separate work governed by [`LICENSE.md`](LICENSE.md). To the extent required by LGPL-2.1 Section 6 for statically linked binaries, relinking compliance materials will be provided upon written request via email at **`marwan2000@wp.pl`** or through GitHub Issues at `https://github.com/marwan2041/Geardis`.

---

## 5. lwIP (Modified BSD License)

Copyright (c) 2001–2004 Swedish Institute of Computer Science. All rights reserved.

```text
Redistribution and use in source and binary forms, with or without modification,
are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.
2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.
3. The name of the author may not be used to endorse or promote products derived
   from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE AUTHOR "AS IS" AND ANY EXPRESS OR IMPLIED
WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF
MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT
SHALL THE AUTHOR BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL,
EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING
IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY
OF SUCH DAMAGE.
```

---

## 6. BearSSL (MIT License — v0.0.8+)

Copyright (c) 2016 Thomas Pornin <pornin@bolet.org> — https://bearssl.org/

```text
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```

---

## 7. AnimatedGIF (Apache License 2.0 — v0.0.1 to v0.0.3 Only)

Copyright (c) Larry Bank (BitBank Software, Inc.) — https://github.com/bitbank2/AnimatedGIF  
Licensed under the Apache License, Version 2.0: https://www.apache.org/licenses/LICENSE-2.0

```text
Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
