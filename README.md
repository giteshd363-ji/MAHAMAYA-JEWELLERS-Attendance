# MAHAMAYA JEWELLERS Attendance Sheet

यह Android project multi-mobile attendance app का foundation है।

## Final features planned
- Employee: Mobile Number + common PIN
- First-time OTP/device verification
- Present / Half Day / Absent
- Date-wise attendance history
- Cloud Firestore sync
- Admin + Sub-Admin
- Add/remove employees
- Salary calculation
- Attendance app icon

## Firebase setup
1. Firebase Console में Android app बनाइए।
2. Package name: `com.mahamayajewellers.attendance`
3. Phone Authentication और Firestore enable करें।
4. Firebase से `google-services.json` डाउनलोड करके `app/` folder में रखें।
5. फिर Android Studio में project खोलकर build करें।

> अभी PIN validation demo-level है। Production version में PIN को plain text में store नहीं करना चाहिए; server-side/secure rules और OTP verification लागू करना जरूरी है।
