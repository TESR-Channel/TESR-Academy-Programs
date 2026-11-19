# TESR Academy Program — programs.tesracademy.com

หน้ารวมโปรแกรมของ TESR Academy · Made by TESR

เปิดใช้งาน: https://programs.tesracademy.com/
(ลิงก์สำรองระหว่างรอ DNS: https://tesr-channel.github.io/TESR-Academy-Programs/)

## โปรแกรมในหน้านี้

| โปรแกรม | Repo | ลิงก์ |
|---|---|---|
| TESR AI Vision Trainer | `AI_vision_Trainer` | https://tesr-channel.github.io/AI_vision_Trainer/ |
| TESR ROI Studio | `AI_ROI_Designer` | https://tesr-channel.github.io/AI_ROI_Designer/ |
| TESR Image Processing Lab | `image_processing_lab` | https://tesr-channel.github.io/image_processing_lab/ |
| TESR Robot Builder | `TESR-Robot-builder-` | https://tesr-channel.github.io/TESR-Robot-builder-/ |
| TESR Pincer Studio | `TESR_Pincers_Studio` | https://tesr-channel.github.io/TESR_Pincers_Studio/ |
| TESR Serial Studio | `serial_studio` | https://tesr-channel.github.io/serial_studio/ |
| TESR BOM Viewer | `PCB_bom_viewer` | https://tesr-channel.github.io/PCB_bom_viewer/ |

## เพิ่ม/แก้โปรแกรม
แก้ที่ตัวแปร `APPS` ใน `index.html` ที่เดียว (name, desc, url, icon, tags)
ไอคอนใหม่ใส่ไว้ในโฟลเดอร์ `icons/` (SVG หรือ PNG สี่เหลี่ยมจัตุรัส 512×512 พื้นทึบ)
มีไม่เกิน 6 แอป หน้าเว็บจะเรียง 3 คอลัมน์ ถ้าเกินจะเป็น 4 คอลัมน์บนจอคอมเอง (มือถือ 3 คอลัมน์เสมอ)

## ขึ้นเว็บ (GitHub Pages)
1. Settings → Pages → Source: Deploy from a branch → `main` / `(root)` → Save
2. DNS ของ tesracademy.com (จดไว้ที่ Z.com, name server `ns-a*.cloud.z.com`) เพิ่มเรคคอร์ด:
   `programs  CNAME  tesr-channel.github.io`
3. Settings → Pages → Custom domain: `programs.tesracademy.com` → Save (ไฟล์ `CNAME` ใน repo ตั้งค่าไว้ให้แล้ว)
4. พอ DNS check ผ่าน ติ๊ก **Enforce HTTPS**

หน้าเดียวกันของฝั่ง TESR Shop (โปรแกรมภายในทีม): https://programs.tesrshop.com/ · repo `TESR-Programs`
