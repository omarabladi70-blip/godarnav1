# دليل الأمان وحماية البيانات - GoDarna

## 🛡️ نظرة عامة على الأمان
تطبيق GoDarna يضع أمان وخصوصية المستخدمين في المقدمة، مع تطبيق أفضل الممارسات العالمية وأحدث تقنيات الحماية.

---

## 🔐 أمان المصادقة والوصول

### 🎯 نظام OTP الآمن
```typescript
// تشفير وحفظ رموز OTP
const generateSecureOTP = () => {
  const otp = crypto.randomInt(100000, 999999);
  const hashedOTP = bcrypt.hashSync(otp.toString(), 12);
  const expiresAt = new Date(Date.now() + 10 * 60 * 1000); // 10 دقائق
  
  return {
    code: otp,
    hashedCode: hashedOTP,
    expiresAt
  };
};
```

### 🔑 إدارة الجلسات
- **JWT Tokens**: رموز آمنة مع انتهاء صلاحية
- **Refresh Tokens**: تجديد تلقائي للجلسات
- **Session Timeout**: إنهاء الجلسة بعد عدم النشاط
- **Multi-Device Support**: إدارة الجلسات عبر أجهزة متعددة

### 🚫 الحماية من الهجمات
```sql
-- حماية من هجمات Brute Force
CREATE TABLE failed_login_attempts (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    email VARCHAR(255) NOT NULL,
    ip_address INET NOT NULL,
    attempt_count INTEGER DEFAULT 1,
    blocked_until TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- قاعدة الحماية: 5 محاولات خاطئة = حظر لمدة 30 دقيقة
CREATE OR REPLACE FUNCTION check_login_attempts(
    p_email VARCHAR(255),
    p_ip_address INET
) RETURNS BOOLEAN AS $$
DECLARE
    attempt_count INTEGER;
BEGIN
    SELECT COALESCE(attempt_count, 0) INTO attempt_count
    FROM failed_login_attempts 
    WHERE email = p_email AND ip_address = p_ip_address
    AND (blocked_until IS NULL OR blocked_until < NOW());
    
    RETURN attempt_count < 5;
END;
$$ LANGUAGE plpgsql;
```

---

## 🏛️ أمان قاعدة البيانات

### 🔒 Row Level Security (RLS)
```sql
-- مثال على سياسة RLS متقدمة
CREATE POLICY "Advanced user data protection" ON users
FOR ALL USING (
    -- المستخدم يمكنه الوصول لبياناته فقط
    auth.uid() = id
    OR
    -- المديرون يمكنهم الوصول للبيانات العامة فقط
    (
        EXISTS (
            SELECT 1 FROM users 
            WHERE id = auth.uid() AND role = 'admin'
        )
        AND 
        -- استثناء البيانات الحساسة
        current_setting('request.jwt.claims')::json->>'role' = 'admin'
    )
);
```

### 🔐 تشفير البيانات الحساسة
```sql
-- تشفير أرقام الهواتف والمعلومات الحساسة
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- وظيفة تشفير البيانات
CREATE OR REPLACE FUNCTION encrypt_sensitive_data(data TEXT)
RETURNS TEXT AS $$
BEGIN
    RETURN encode(
        encrypt(
            data::bytea, 
            current_setting('app.encryption_key')::bytea, 
            'aes'
        ), 
        'base64'
    );
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- وظيفة فك التشفير
CREATE OR REPLACE FUNCTION decrypt_sensitive_data(encrypted_data TEXT)
RETURNS TEXT AS $$
BEGIN
    RETURN convert_from(
        decrypt(
            decode(encrypted_data, 'base64'),
            current_setting('app.encryption_key')::bytea,
            'aes'
        ),
        'UTF8'
    );
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

### 🛡️ حماية من SQL Injection
```dart
// استخدام Prepared Statements في Flutter
Future<List<Property>> searchProperties(String city, double maxPrice) async {
  // ✅ طريقة آمنة
  final result = await supabase
      .from('properties')
      .select()
      .eq('city', city)
      .lte('price_per_month', maxPrice);
  
  return result.map((data) => Property.fromJson(data)).toList();
}
```

---

## 🌐 أمان الشبكة والاتصالات

### 🔐 HTTPS والتشفير
```yaml
# إعدادات SSL/TLS في Supabase
ssl_config:
  min_version: "TLSv1.2"
  ciphers: 
    - "ECDHE-RSA-AES256-GCM-SHA384"
    - "ECDHE-RSA-AES128-GCM-SHA256"
  hsts_enabled: true
  hsts_max_age: 31536000
```

### 🛡️ حماية API
```typescript
// Rate Limiting للحماية من DDoS
const rateLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 دقيقة
  max: 100, // حد أقصى 100 طلب لكل IP
  message: {
    error: "تم تجاوز حد الطلبات المسموح",
    retry_after: 15 * 60
  }
});

// CORS Configuration
const corsOptions = {
  origin: ['https://godarna.ma', 'https://app.godarna.ma'],
  credentials: true,
  optionsSuccessStatus: 200
};
```

### 🔍 مراقبة الأنشطة المشبوهة
```sql
-- تتبع الأنشطة المشبوهة
CREATE TABLE security_events (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID REFERENCES users(id),
    event_type VARCHAR(50) NOT NULL, -- login, data_access, payment, etc.
    ip_address INET,
    user_agent TEXT,
    risk_score INTEGER DEFAULT 0, -- 0-100
    details JSONB,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- وظيفة حساب مستوى المخاطر
CREATE OR REPLACE FUNCTION calculate_risk_score(
    p_user_id UUID,
    p_event_type VARCHAR(50),
    p_ip_address INET
) RETURNS INTEGER AS $$
DECLARE
    risk_score INTEGER := 0;
    usual_ip BOOLEAN := FALSE;
    recent_events INTEGER;
BEGIN
    -- فحص الـ IP المعتاد
    SELECT EXISTS(
        SELECT 1 FROM security_events 
        WHERE user_id = p_user_id 
        AND ip_address = p_ip_address
        AND created_at > NOW() - INTERVAL '30 days'
    ) INTO usual_ip;
    
    IF NOT usual_ip THEN
        risk_score := risk_score + 30;
    END IF;
    
    -- فحص تكرار العمليات
    SELECT COUNT(*) INTO recent_events
    FROM security_events
    WHERE user_id = p_user_id 
    AND event_type = p_event_type
    AND created_at > NOW() - INTERVAL '1 hour';
    
    IF recent_events > 10 THEN
        risk_score := risk_score + 40;
    END IF;
    
    RETURN LEAST(risk_score, 100);
END;
$$ LANGUAGE plpgsql;
```

---

## 📱 أمان التطبيق المحمول

### 🔐 حماية البيانات المحلية
```dart
// تشفير البيانات المحفوظة محلياً
class SecureStorage {
  static const _storage = FlutterSecureStorage(
    aOptions: AndroidOptions(
      encryptedSharedPreferences: true,
      keyCipherAlgorithm: KeyCipherAlgorithm.RSA_ECB_OAEPwithSHA_256andMGF1Padding,
      storageCipherAlgorithm: StorageCipherAlgorithm.AES_GCM_NoPadding,
    ),
    iOptions: IOSOptions(
      accessibility: IOSAccessibility.first_unlock_this_device,
    ),
  );
  
  static Future<void> storeSecurely(String key, String value) async {
    await _storage.write(key: key, value: value);
  }
  
  static Future<String?> getSecurely(String key) async {
    return await _storage.read(key: key);
  }
}
```

### 🛡️ حماية من Reverse Engineering
```dart
// إخفاء المفاتيح الحساسة
class SecurityConfig {
  static const String _obfuscatedApiKey = "xK9mP2nQ7wR5tY8uI3oP6aS4dF7gH1jK";
  
  static String get apiKey {
    // فك التشويش
    return String.fromCharCodes(_obfuscatedApiKey.codeUnits.map((c) => c ^ 42));
  }
}

// فحص التطبيق للتأكد من عدم التلاعب
class IntegrityChecker {
  static Future<bool> checkAppIntegrity() async {
    try {
      // فحص التوقيع الرقمي
      final packageInfo = await PackageInfo.fromPlatform();
      final signature = await _getAppSignature();
      
      return _verifySignature(signature);
    } catch (e) {
      return false;
    }
  }
}
```

### 🔒 حماية الشاشة
```dart
// منع لقطات الشاشة في الشاشات الحساسة
class SecureScreen extends StatefulWidget {
  @override
  _SecureScreenState createState() => _SecureScreenState();
}

class _SecureScreenState extends State<SecureScreen> with WidgetsBindingObserver {
  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addObserver(this);
    _enableScreenSecurity();
  }
  
  void _enableScreenSecurity() async {
    await FlutterWindowManager.addFlags(FlutterWindowManager.FLAG_SECURE);
  }
  
  @override
  void dispose() {
    _disableScreenSecurity();
    WidgetsBinding.instance.removeObserver(this);
    super.dispose();
  }
  
  void _disableScreenSecurity() async {
    await FlutterWindowManager.clearFlags(FlutterWindowManager.FLAG_SECURE);
  }
}
```

---

## 💰 أمان المدفوعات والمعاملات المالية

### 🛡️ حماية معاملات الدفع عند التسليم
```sql
-- تتبع آمن للمدفوعات النقدية
CREATE TABLE secure_cash_payments (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    booking_id UUID NOT NULL REFERENCES bookings(id),
    payment_hash VARCHAR(64) NOT NULL, -- hash للتحقق من التلاعب
    owner_confirmation_token VARCHAR(32),
    renter_confirmation_token VARCHAR(32),
    amount_encrypted TEXT, -- المبلغ مشفر
    location_hash VARCHAR(64), -- موقع التسليم مُشفر
    timestamp_signature TEXT, -- توقيع زمني
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- وظيفة إنشاء رمز تأكيد آمن
CREATE OR REPLACE FUNCTION generate_confirmation_token()
RETURNS VARCHAR(32) AS $$
BEGIN
    RETURN encode(gen_random_bytes(16), 'hex');
END;
$$ LANGUAGE plpgsql;
```

### 🔐 حماية البيانات المالية
```dart
// تشفير البيانات المالية قبل الإرسال
class PaymentSecurity {
  static Future<String> encryptPaymentData(Map<String, dynamic> data) async {
    final key = await _getEncryptionKey();
    final plaintext = jsonEncode(data);
    
    final encrypter = Encrypter(AES(key));
    final iv = IV.fromSecureRandom(16);
    
    final encrypted = encrypter.encrypt(plaintext, iv: iv);
    
    return base64Encode(iv.bytes + encrypted.bytes);
  }
  
  static Future<Map<String, dynamic>> decryptPaymentData(String encryptedData) async {
    final key = await _getEncryptionKey();
    final bytes = base64Decode(encryptedData);
    
    final iv = IV(bytes.sublist(0, 16));
    final encryptedBytes = bytes.sublist(16);
    
    final encrypter = Encrypter(AES(key));
    final decrypted = encrypter.decrypt(Encrypted(encryptedBytes), iv: iv);
    
    return jsonDecode(decrypted);
  }
}
```

---

## 📊 مراقبة الأمان والإنذار المبكر

### 🚨 نظام الإنذار المبكر
```sql
-- إعدادات التنبيهات الأمنية
CREATE TABLE security_alerts (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    alert_type VARCHAR(50) NOT NULL,
    severity VARCHAR(20) NOT NULL, -- low, medium, high, critical
    description TEXT NOT NULL,
    affected_users UUID[],
    auto_resolved BOOLEAN DEFAULT FALSE,
    resolved_at TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- وظيفة إرسال تنبيه أمني
CREATE OR REPLACE FUNCTION trigger_security_alert(
    p_alert_type VARCHAR(50),
    p_severity VARCHAR(20),
    p_description TEXT,
    p_affected_users UUID[] DEFAULT NULL
) RETURNS UUID AS $$
DECLARE
    alert_id UUID;
BEGIN
    INSERT INTO security_alerts (alert_type, severity, description, affected_users)
    VALUES (p_alert_type, p_severity, p_description, p_affected_users)
    RETURNING id INTO alert_id;
    
    -- إرسال إشعار فوري للمديرين
    PERFORM send_admin_notification(
        'تنبيه أمني: ' || p_alert_type,
        p_description,
        'security_alert'
    );
    
    RETURN alert_id;
END;
$$ LANGUAGE plpgsql;
```

### 📈 مؤشرات الأمان
```dart
// مراقبة مؤشرات الأمان في الوقت الفعلي
class SecurityMonitoring {
  static Future<SecurityMetrics> getSecurityMetrics() async {
    final response = await supabase
        .from('security_events')
        .select('event_type, risk_score, created_at')
        .gte('created_at', DateTime.now().subtract(Duration(days: 7)));
    
    return SecurityMetrics.fromData(response);
  }
  
  static Stream<SecurityAlert> watchSecurityAlerts() {
    return supabase
        .from('security_alerts')
        .stream(primaryKey: ['id'])
        .eq('auto_resolved', false)
        .map((data) => SecurityAlert.fromJson(data));
  }
}
```

---

## 🔧 إعدادات الأمان للمطورين

### 🛠️ بيئة التطوير الآمنة
```yaml
# .env.example
# لا تضع القيم الحقيقية هنا!
SUPABASE_URL=your_supabase_url
SUPABASE_ANON_KEY=your_anon_key
ENCRYPTION_KEY=your_32_character_key
JWT_SECRET=your_jwt_secret
ADMIN_EMAIL=admin@godarna.ma

# قائمة بالمتغيرات الحساسة
SENSITIVE_VARS=ENCRYPTION_KEY,JWT_SECRET,DATABASE_PASSWORD
```

### 🔐 إدارة المفاتيح
```dart
// إدارة آمنة للمفاتيح والأسرار
class KeyManager {
  static const String _keyAlias = "godarna_master_key";
  
  static Future<void> initializeKeys() async {
    if (!await _keyExists()) {
      await _generateMasterKey();
    }
  }
  
  static Future<String> getApiKey() async {
    final encryptedKey = await SecureStorage.getSecurely('api_key');
    if (encryptedKey == null) {
      throw SecurityException('API key not found');
    }
    return await _decryptWithMasterKey(encryptedKey);
  }
  
  static Future<void> rotateKeys() async {
    // تدوير المفاتيح كل 90 يوم
    final lastRotation = await SecureStorage.getSecurely('last_key_rotation');
    if (lastRotation != null) {
      final lastDate = DateTime.parse(lastRotation);
      if (DateTime.now().difference(lastDate).inDays < 90) {
        return;
      }
    }
    
    await _generateNewKeys();
    await SecureStorage.storeSecurely(
      'last_key_rotation', 
      DateTime.now().toIso8601String()
    );
  }
}
```

---

## 📋 قائمة فحص الأمان

### ✅ الفحوصات الأساسية
- [ ] **المصادقة**: تفعيل OTP وإدارة الجلسات
- [ ] **التشفير**: HTTPS لجميع الاتصالات
- [ ] **قاعدة البيانات**: تفعيل RLS وتشفير البيانات الحساسة
- [ ] **التطبيق**: حماية من لقطات الشاشة في الشاشات الحساسة
- [ ] **API**: Rate limiting وحماية من DDoS
- [ ] **المراقبة**: تسجيل الأحداث الأمنية
- [ ] **النسخ الاحتياطية**: تشفير وحماية النسخ الاحتياطية

### 🔍 الفحوصات المتقدمة
- [ ] **اختبار الاختراق**: فحص شامل للثغرات
- [ ] **مراجعة الكود**: فحص الكود للثغرات الأمنية
- [ ] **إدارة المخاطر**: تقييم وتصنيف المخاطر
- [ ] **خطة الاستجابة**: خطة للتعامل مع الحوادث الأمنية
- [ ] **التدريب**: تدريب الفريق على أفضل الممارسات الأمنية

---

## 🚨 خطة الاستجابة للحوادث

### 1️⃣ الكشف والتحليل (0-15 دقيقة)
- تحديد نوع الحادثة وشدتها
- تجميع المعلومات الأولية
- إشعار فريق الأمان

### 2️⃣ الاحتواء (15-60 دقيقة)
- عزل الأنظمة المتأثرة
- منع انتشار الضرر
- حفظ الأدلة الرقمية

### 3️⃣ الإزالة والاسترداد (1-24 ساعة)
- إزالة التهديد
- استعادة الأنظمة
- التحقق من سلامة البيانات

### 4️⃣ الدروس المستفادة (بعد الحل)
- تحليل الحادثة
- تحديث الإجراءات الأمنية
- تدريب الفريق

---

## 📞 جهات الاتصال الأمنية

### 🛡️ فريق الأمان
- **مسؤول الأمان الرئيسي**: security@godarna.ma
- **خط الطوارئ الأمنية**: +212-XXX-XXXX
- **تقرير الثغرات**: security-report@godarna.ma

### ⚖️ الامتثال القانوني
- **مسؤول حماية البيانات**: privacy@godarna.ma
- **الشؤون القانونية**: legal@godarna.ma
- **الامتثال**: compliance@godarna.ma

---

## 📚 الموارد والمراجع

### 📖 المعايير المتبعة
- **ISO 27001**: إدارة أمن المعلومات
- **OWASP**: أفضل الممارسات لأمان التطبيقات
- **GDPR**: حماية البيانات الشخصية
- **قانون حماية البيانات المغربي**: الامتثال المحلي

### 🔗 روابط مفيدة
- [OWASP Mobile Security](https://owasp.org/www-project-mobile-security/)
- [Supabase Security Guide](https://supabase.com/docs/guides/auth/security)
- [Flutter Security Best Practices](https://flutter.dev/docs/security)

هذا الدليل يوفر إطار عمل شامل لضمان أمان تطبيق GoDarna وحماية بيانات المستخدمين وفقاً لأعلى المعايير العالمية والمحلية.