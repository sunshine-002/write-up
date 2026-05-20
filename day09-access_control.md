# Broken Access Control
 > คือว่านะ flag อยู่ตรงหน้า เป็นงูงูฉกไปแล้ว
 > แต่เก่งจัง flag แรกที่หาได้ด้วยตัวเอง
## let's solve
1. พอเข้าไปในหน้า profile จะเป็นว่ามันมี role: user อยู่ พอร่วมกับ hint: broken access control แล้วก็เลยพยายามหาว่าแก้ตรงไหนได้บ้าง
2. กด inspect ดูแล้วตรง local storage มันมีข้อมูลที่เป็น json ซึ่งมีคำว่า role อยู่ข้างใน >> เข้า burp suit ไปหาว่ามันเอามาจากไหน เจอว่าได้มาตอน **log in** เข้า กด intercept แล้วก็แก้ role ให้เป็น admin
3. มี admin panel โผล่มา! แต่ไม่เห็นมี flag เลย ทำยังไงดี 
4. เฉลย ต้องไปดู source code แล้วจะเจอหน้า path ไปหา flag `/api/admin/flag` เอาไปวางหน้า get สักที่ แล้วดู response เสร็จ เย่
