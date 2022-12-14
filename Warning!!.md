<div align="center">
 <img width="200px" src="https://upload.wikimedia.org/wikipedia/commons/thumb/1/17/Warning.svg/2219px-Warning.svg.png" />
</div>

# ความต้องการ
* python 3.10 ++
* fastapi == 0.86.0
* uvicorn[standard] == 0.19.0
* python-multipart == 0.0.5
* pyngrok == 5.1.0
* pandas
# ไฟล์/โฟลเดอร์
* การเปลี่ยนที่อยู่ของไฟล์
ห้ามเปลี่ยนที่อยู่ของไฟล์ หรือ โฟรเดอร์ตามรายการที่มี*โดยเด็ดขาดต่อไปนี้!!
```
sangkeeteffect
│   .DS_Store
│   main_app.py*
│   README.md
│   requirements.txt*
│
│
├───admin_templates*
│       admin-config.txt*
│       admin-edit-dataSound.txt*
│       admin-edit-dataSoundRow.txt*
│       admin-edit-editSoundData.txt*
│       admin-edit-textarea.txt*
│       admin-edit.txt*
│       admin-login-wrongToken.txt*
│       admin-login.txt*
│       admin-tem.txt*
│       admin-welcome-showNgrokLink.txt*
│       admin-welcome.txt*
│       admin-checkError.txt*
│
├───data*
│   │   config.json*
│   │   sound_data.json*
│   │
│   └───sound*
│
│
├───modules*
│   │   CheckRequireFile.py*
│   │   KhunSangkeetE_Admin.py*
│   │   KhunSangkeetE_User.py*
│   │
│
└───templates*
        404.html
        add_sound.html
        home.html
        info.html

```


# ปัญหา
+ ฟังก์ชั่นNgrok ต้องใส่ Ngrok Token(หาได้จาก https://dashboard.ngrok.com/) จึงจะใช้งานได้
+ โหมด หรือ ฟังก์ชั่นบางตัวสามารถถูกจำกัดการใช้งานได้
+ การใช้โหมดเก็บข้อมูลด้วยGoogle Sheetอาจมีปัญหา403ในการโหลดไฟล์เสียงเป็นบางครั้ง
+ การขึ้น `Error : No Config File !!` มีสาเหตุได้ 2 อย่างคือ
  + ไม่มีไฟล์ config.json
  + ไฟล์ config.json มีบ้างอย่างผิดพลาด
  
