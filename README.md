<h1 align="center">
  <img src="art/banner.png" alt="SchoolOS: a free school management system / ระบบบริหารโรงเรียนใช้ฟรี" width="100%">
</h1>

<p align="center">
  <a href="https://orbit.mawin.dev/school/"><b>เว็บไซต์และภาพหน้าจอ / Website and pictures</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/orgos-labs/schoolOS/releases/download/manual/manual.pdf">คู่มือ / Manual (PDF)</a>
  &nbsp;·&nbsp;
  <a href="#install">ติดตั้ง / Install</a>
  &nbsp;·&nbsp;
  <a href="#help">แจ้งปัญหา / Help</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/runs%20on-your%20own%20server-204F5E?style=flat-square&labelColor=14172B" alt="runs on: your own server">
  <img src="https://img.shields.io/badge/in-Thai%20and%20English-204F5E?style=flat-square&labelColor=14172B" alt="in: Thai and English">
  <img src="https://img.shields.io/badge/price-free%20for%20schools-204F5E?style=flat-square&labelColor=14172B" alt="price: free for schools">
</p>

<p align="center">
  ระบบบริหารโรงเรียนที่แต่ละโรงเรียนติดตั้งและดูแลเองบนเซิร์ฟเวอร์ของตัวเอง<br>
  A school management system that each school installs and runs on its own server.
</p>

<a name="what-it-does"></a>
## ทำอะไรได้ / What it does

| | |
|---|---|
| **งานสอน**<br>Teaching | เช็กชื่อ ตารางสอน คะแนนที่ส่งเข้า SGS ชุมนุมและวิชาเลือก<br>Attendance, timetables, scores that go into SGS, clubs and electives |
| **ผู้ปกครองและการดูแล**<br>Families and care | ดูการมาเรียน ส่งใบลา คะแนนความประพฤติ เยี่ยมบ้าน และการให้คำปรึกษา<br>Attendance and leave for parents, conduct points, home visits and counselling |
| **งานสารบรรณและบุคลากร**<br>Office and staff | บันทึกข้อความพร้อมลายเซ็น หนังสือรับส่ง หนังสือเวียน ใบลา งบประมาณ และสลิปเงินเดือน<br>Signed memos, letters, circulars, staff leave, budget and pay slips |
| **รับสมัครและการเงิน**<br>Admissions and fees | ใบสมัครออนไลน์ สอบ Pre-Test ประกาศผล และค่าเทอมด้วย QR พร้อมเพย์<br>Online applications, pre-tests, results, and fees with a PromptPay QR code |
| **เว็บไซต์โรงเรียน**<br>School website | ข่าว เอกสาร ทำเนียบบุคลากร และหน้าที่จัดวางเองได้<br>News, documents, a staff directory and pages you arrange yourself |
| **ดูแลระบบ**<br>Running it | ติดตั้งคำสั่งเดียว สำรองข้อมูลทุกคืน และอัปเดตเมื่อผู้ดูแลอนุมัติ<br>One command to install, a backup every night, and updates only when you approve |

[ดูทุกความสามารถพร้อมภาพ / See every feature, with pictures](https://orbit.mawin.dev/school/)

<a name="install"></a>
## ติดตั้ง / Install

บนเซิร์ฟเวอร์ Linux ที่มีหน่วยความจำอย่างน้อย 2 GB / On a Linux server with at least 2 GB of memory:

```sh
curl -fsSL https://orbit.mawin.dev/school/install.sh | sudo sh
```

ใช้ได้เมื่อมีรุ่นแรกใน [Releases](https://github.com/orgos-labs/schoolOS/releases) แล้ว / This works once the first version is under [Releases](https://github.com/orgos-labs/schoolOS/releases).

<a name="help"></a>
## แจ้งปัญหา / Report a problem

[เปิด Issue](https://github.com/orgos-labs/schoolOS/issues/new) ได้ทั้งปัญหาและข้อเสนอแนะ ห้ามใส่ชื่อ คะแนน หรือภาพข้อมูลจริงของนักเรียน เพราะทุกคนอ่านได้ ปัญหาความปลอดภัยให้[แจ้งแบบส่วนตัว](https://github.com/orgos-labs/schoolOS/security/advisories/new) เราไม่รับโค้ดจากภายนอก

[Open an issue](https://github.com/orgos-labs/schoolOS/issues/new) for a problem or an idea. Leave out names, scores and pictures of real students: everyone can read issues. Report security problems [privately](https://github.com/orgos-labs/schoolOS/security/advisories/new). We do not accept code.

## Agreement

SchoolOS ใช้งานได้ฟรีสำหรับโรงเรียน แต่ไม่ใช่โอเพนซอร์ส ซอร์สโค้ดไม่เปิดเผย / SchoolOS is free for schools, but it is not open source. Its source code is private.

<details><summary>ข้อตกลงการใช้งานฉบับเต็ม</summary>

รุ่น 1.1 วันที่ 26 ธันวาคม 2569 ระหว่างคุณกับ orgos-labs ("เรา")

**1.** ขอบเขต "SchoolOS" หมายถึงโปรแกรม SchoolOS เว็บไซต์ ส่วนขยาย Chrome และเอกสาร รวมถึงรุ่นปรับปรุง เมื่อคุณติดตั้งหรือใช้งาน SchoolOS ถือว่าคุณยอมรับข้อตกลงนี้ หากยอมรับแทนโรงเรียนหรือองค์กรอื่น คุณยืนยันว่ามีอำนาจทำเช่นนั้น

**2.** สิ่งที่ทำได้ คุณทำสิ่งต่อไปนี้ได้โดยไม่เสียค่าใช้จ่าย ไม่จำกัดเวลา จำนวนนักเรียน และจำนวนบุคลากร  
(ก) ติดตั้งและใช้ SchoolOS สำหรับโรงเรียนของคุณ หรือโรงเรียนที่คุณรับผิดชอบ  
(ข) ใช้งานบนเซิร์ฟเวอร์ของคุณเอง หรือเซิร์ฟเวอร์ที่คุณเช่า  
(ค) ทำสำเนาเพื่อสำรองและเพื่อย้ายไปเซิร์ฟเวอร์อื่น

**3.** งานบริการ คุณคิดค่าแรงของคุณเองกับโรงเรียนได้ เช่น การติดตั้ง ดูแลเซิร์ฟเวอร์ ย้ายข้อมูล ช่วยเหลือผู้ใช้ และอบรม ก่อนรับเงิน คุณต้องแจ้งว่าตัว SchoolOS ใช้งานได้ฟรีและดาวน์โหลดได้จากที่ใด และต้องไม่ทำให้เข้าใจว่าคุณเป็นผู้สร้าง SchoolOS หรือเป็นตัวแทนของเรา

**4.** สิ่งที่ห้ามทำ หากไม่ได้รับอนุญาตเป็นหนังสือจากเรา ห้าม  
(ก) แก้ไข SchoolOS หรือใช้รุ่นที่แก้ไขแล้ว  
(ข) เผยแพร่หรือส่งต่อ SchoolOS ซอร์สโค้ด หรือรุ่นที่แก้ไขแล้ว ให้แจ้งที่อยู่หน้าเว็บของเราแทน  
(ค) ขาย ให้เช่า หรือให้สิทธิใช้ SchoolOS โดยคิดเงิน รวมถึงคิดเงินค่าสำเนา การดาวน์โหลด หรือสิทธิในการใช้  
(ง) เผยแพร่ SchoolOS ในชื่ออื่น หรือลบชื่อและประกาศของเรา  
(จ) นำส่วนหนึ่งส่วนใดของ SchoolOS ไปใช้ในผลิตภัณฑ์อื่น หรือใช้ฝึกโปรแกรมที่เขียนโค้ด  
สิ่งที่คุณตั้งค่า เขียน ออกแบบ หรืออัปโหลดใน SchoolOS ไม่ถือเป็นการแก้ไข SchoolOS รวมถึงการตั้งค่าตามคู่มือการติดตั้ง

**5.** ซอร์สโค้ด ซอร์สโค้ดไม่เปิดเผย การมีสำเนาซอร์สโค้ดไม่ได้ให้สิทธิใช้ คัดลอก แก้ไข หรือเผยแพร่ ต้องได้รับอนุญาตเป็นหนังสือจากเรา

**6.** รับแจ้งปัญหา ไม่รับโค้ด คุณแจ้งข้อผิดพลาด เหตุขัดข้อง และข้อเสนอแนะผ่าน Issues ได้ เราไม่รับโค้ด เราอาจนำสิ่งที่คุณแจ้งไปปรับปรุง SchoolOS โดยไม่มีค่าตอบแทนและไม่จำกัดเวลา ห้ามใส่ชื่อ คะแนน หรือข้อมูลส่วนบุคคลอื่นในการแจ้ง และให้แจ้งปัญหาด้านความปลอดภัยแบบส่วนตัวตามที่อธิบายในหน้า GitHub ของเรา

**7.** ข้อมูลของคุณ ข้อมูลที่กรอกใน SchoolOS เป็นของโรงเรียน เราไม่ได้รับสิทธิใด ๆ และไม่ได้รับสำเนาของข้อมูลนั้น SchoolOS เก็บข้อมูลไว้ในเซิร์ฟเวอร์ที่คุณเลือก โรงเรียนเป็นผู้ตัดสินใจว่าจะเก็บข้อมูลใดและใครเห็นได้ และรับผิดชอบเรื่องดังกล่าวตามกฎหมายคุ้มครองข้อมูลส่วนบุคคล รวมถึงการสำรองข้อมูลและเซิร์ฟเวอร์ เพื่อเสนอรุ่นปรับปรุง SchoolOS จะขอรายการที่ลงลายมือชื่อดิจิทัลจากเว็บไซต์ของเรา และจะส่งข้อมูลรุ่นที่โรงเรียนใช้เฉพาะเมื่อผู้ดูแลเปิดไว้เท่านั้น มีบางอย่างที่ส่งไปยังผู้ให้บริการอื่นเมื่อคุณเปิดใช้เท่านั้น เช่น ใบรับรองฟรีสำหรับที่อยู่เว็บ (Let's Encrypt) และการตรวจสอบโปรแกรมอัตโนมัติในแบบฟอร์มสำหรับบุคคลทั่วไป (Cloudflare Turnstile)

**8.** รุ่นปรับปรุงและการเปลี่ยนแปลง เราอาจออกรุ่นใหม่หรือหยุดพัฒนา โดยไม่มีหน้าที่ต้องทำ รุ่นใหม่อาจมีเงื่อนไขใหม่ ซึ่งจะแสดงก่อนที่คุณติดตั้ง รุ่นที่คุณมีอยู่แล้วยังใช้ได้ฟรีตามเงื่อนไขที่มาพร้อมกับรุ่นนั้น

**9.** ซอฟต์แวร์ของผู้อื่น SchoolOS มีซอฟต์แวร์และแบบอักษรของผู้อื่นรวมอยู่ ส่วนเหล่านั้นยังอยู่ภายใต้สัญญาอนุญาตของตนเอง ซึ่งแนบมาในไฟล์ THIRD-PARTY-NOTICES.txt หากสัญญานั้นให้สิทธิในส่วนดังกล่าวมากกว่า ให้ใช้ตามสัญญานั้น รวมถึงการเปลี่ยนไลบรารีที่อยู่ภายใต้ LGPL และการตรวจสอบโปรแกรมเท่าที่สัญญานั้นอนุญาต

**10.** ความเป็นเจ้าของ เราไม่ได้ขาย SchoolOS ให้คุณ สิทธิทั้งหมดที่ข้อตกลงนี้ไม่ได้ให้ไว้ยังเป็นของเรา ชื่อและโลโก้ไม่รวมอยู่ในการอนุญาต ยกเว้นการกล่าวถึงตามจริงว่าคุณใช้อะไร

**11.** ไม่มีการรับประกัน SchoolOS ใช้งานได้ฟรีและให้ใช้ตามสภาพที่เป็นอยู่ เราไม่รับรองว่าจะไม่มีข้อผิดพลาด พร้อมใช้งานเสมอ หรือเหมาะกับวัตถุประสงค์ใด โปรดตรวจผลลัพธ์ที่สำคัญ เช่น คะแนน การเข้าเรียน การรับสมัคร และใบเรียกเก็บเงิน ก่อนนำไปใช้

**12.** ความรับผิด เท่าที่กฎหมายอนุญาต เราไม่รับผิดต่อการสูญหายของข้อมูล เงิน หรือเวลาที่เกิดจากการใช้ SchoolOS ข้อตกลงนี้ไม่จำกัดความรับผิดที่กฎหมายไม่ให้จำกัด เช่น กรณีเสียชีวิต บาดเจ็บ จงใจ หรือประมาทเลินเล่ออย่างร้ายแรง

**13.** การสิ้นสุด คุณเลิกใช้ได้ทุกเมื่อโดยถอนการติดตั้ง SchoolOS หากคุณทำผิดข้อตกลง เราอาจแจ้งเป็นหนังสือพร้อมเหตุผล หากไม่แก้ไขภายใน 30 วัน สิทธิการใช้งานจะสิ้นสุด ข้อมูลยังเป็นของคุณและคุณส่งออกได้

**14.** กฎหมายและภาษา ใช้กฎหมายไทย ศาลไทยเป็นผู้พิจารณา เว้นแต่กฎหมายคุ้มครองผู้บริโภคในที่ที่คุณอยู่กำหนดเป็นอย่างอื่น หากสองภาษาไม่ตรงกัน ให้ถือฉบับภาษาไทยเป็นหลัก หากข้อใดใช้ไม่ได้ ข้ออื่นยังมีผล

</details>

<details><summary>The full user agreement</summary>

Version 1.1, 26 December 2026. Between you and orgos-labs ("we").

**1.** What this covers. "SchoolOS" means the SchoolOS program, its website, its Chrome extension and its documents, with their updates. By installing or using SchoolOS you accept this agreement. If you accept it for a school or another organisation, you confirm that you may do so.

**2.** What you may do. You may, free of charge and without a limit on time, pupils or staff:  
(a) install and use SchoolOS for your school, or for the schools you are responsible for;  
(b) run it on your own servers, or on servers you rent;  
(c) make copies for backup and for moving to another server.

**3.** Services. You may charge a school for your own work, such as installing, hosting, moving data, support and training. Before you are paid, you must say that SchoolOS itself is free and where to get it. You must not make it look as if you made SchoolOS or act for us.

**4.** What you must not do. Without our written permission, you must not:  
(a) change SchoolOS, or use a changed version;  
(b) publish or pass on SchoolOS, its source code or a changed version. Give people the address of our own page instead;  
(c) sell, rent out or license SchoolOS, or charge for a copy, a download or permission to use it;  
(d) publish SchoolOS under another name, or remove our name and notices;  
(e) use parts of SchoolOS in another product, or to train a program that writes code.  
What you set, write, design or upload in SchoolOS is not a change to SchoolOS. Neither is setting the options that the installation guide describes.

**5.** The source code. The source code is private. Having a copy of it gives no permission to use, copy, change or share it. That needs a written permission from us.

**6.** Reports, not code. You are welcome to report faults, incidents and ideas as issues. We do not accept code. We may use what you report to improve SchoolOS, free of charge and without a limit on time. Never put names, scores or other personal information in a report, and send security problems privately, as our page on GitHub explains.

**7.** Your data. What you enter into SchoolOS belongs to your school. We receive no right to it and no copy of it. SchoolOS stores it on the server you choose. The school decides what is collected and who may see it, and is responsible for that under the law on personal data, for its backups and for its server. To offer updates, SchoolOS asks our website for a signed list. It sends information about your school's version only if an administrator turned that on. A few things go to others only because you use them, such as a free certificate for your web address (Let's Encrypt) and a check against robots on forms for visitors (Cloudflare Turnstile).

**8.** Updates and changes. We may publish new versions, or stop. We do not have to. A new version may come with new terms, which are shown before you install it. A version you already have stays free under the terms it came with.

**9.** Software from others. SchoolOS contains software and fonts from others. They keep their own licenses, which come with SchoolOS in THIRD-PARTY-NOTICES.txt. Where such a license gives you more rights to that part, it applies. This includes replacing a library under the LGPL, and examining the program as far as that license allows.

**10.** Ownership. SchoolOS is not sold to you. All rights that this agreement does not give stay with us. The name and the logo are not part of the permission, except to say truthfully what you use.

**11.** No warranty. SchoolOS is free, so it comes as it is. We do not promise that it has no faults, is always available or fits a purpose. Check important results, such as scores, attendance, admissions and bills, before you rely on them.

**12.** Liability. As far as the law allows, we are not liable for loss of data, money or time from using SchoolOS. Nothing here limits liability that the law does not let us limit, such as for death, injury, intent or gross negligence.

**13.** Ending. You may stop at any time by removing SchoolOS. If you break this agreement, we may write to you with the reason. If you do not correct it within 30 days, your permission ends. Your data stays yours, and you may export it.

**14.** Law and language. Thai law applies. The courts of Thailand decide, unless consumer law where you live says otherwise. The Thai text decides if the two differ. If one clause is not valid, the others stay.

</details>

© 2026 orgos-labs
