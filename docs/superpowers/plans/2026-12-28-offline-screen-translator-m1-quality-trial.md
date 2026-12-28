# แอพแปลหน้าจอออฟไลน์ — งานชิ้นที่ 1: APK ทดลองคุณภาพ — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** APK ที่ CEO ติดตั้งบน Galaxy S27 Ultra แล้วเลือกหรือแชร์ภาพแคปจอเข้ามา เพื่อดูคำแปล อังกฤษ/จีน/ญี่ปุ่น → ไทย แบบออฟไลน์ พร้อมอภิธานศัพท์ ก่อนตัดสินใจสร้างปุ่มลอย

**Architecture:** โมดูล `core` เป็น Kotlin/JVM ล้วน ถือตรรกะทั้งหมดที่ทดสอบได้โดยไม่มีเครื่องจริง (เดาภาษา อภิธานศัพท์ CSV สายงานแปล) โมดูล `app` เป็น Android บาง ๆ ที่ต่อ ML Kit เข้ากับ interface ของ `core` และแสดงผล ตัวแปลอยู่หลัง interface `Translator` เพื่อสลับได้ถ้าคุณภาพไม่ผ่าน

**Tech Stack:** Kotlin, Gradle (Kotlin DSL), JUnit 5, kotlinx-coroutines, Jetpack Compose, ML Kit Text Recognition v2 (Latin/Chinese/Japanese แบบ bundled), ML Kit Translate, GitHub Actions

**Spec:** `docs/superpowers/specs/2026-12-28-offline-screen-translator-design.md` (อยู่ใน repo scentandsense ให้คัดลอกเข้า repo ใหม่ในงานที่ 1)

**Repo:** `offline-screen-translator` (repo ใหม่ แยกจาก scentandsense)

**นอกขอบเขตงานชิ้นนี้:** ปุ่มลอย การจับภาพจอ (MediaProjection) การวางคำแปลทับจอ โหมดลากกรอบ Room — อยู่ในงานชิ้นที่ 2 ซึ่งจะวางแผนหลัง CEO ตัดสินเรื่องคุณภาพ

## Global Constraints

- minSdk 30; applicationId `th.co.scentandsense.screentranslator`
- ภาษาต้นทาง: อังกฤษ จีน (ตัวย่อและตัวเต็ม) ญี่ปุ่น; ภาษาปลายทาง: ไทยเท่านั้น
- ภาพอยู่ในหน่วยความจำเท่านั้น ห้ามเขียนลงดิสก์
- แอพไม่ส่งข้อมูลออกนอกเครื่อง ยกเว้นการดาวน์โหลดชุดภาษาของ ML Kit; ห้ามเพิ่มไลบรารี analytics หรือ crash reporting
- บันทึกการทำงานห้ามมีข้อความจากภาพ มีเฉพาะขั้นตอน เวลา (ms) จำนวนบล็อก และข้อผิดพลาด
- คำในอภิธานศัพท์มีผลเหนือคำแปลของเครื่องเสมอ
- UI และข้อความแจ้งเตือนทั้งหมดเป็นภาษาไทย
- ตรวจเวอร์ชันและ API ของ ML Kit / Android กับเอกสารฉบับปัจจุบันก่อนเขียนโค้ดที่ใช้ (spec ระบุว่ายังไม่ได้ตรวจซ้ำ)

## Review Focus

1. ภาพไม่มีข้อความ หรืออ่านไม่ออก → แสดง "ไม่พบข้อความในภาพนี้" ไม่ค้าง ไม่ว่างเปล่า (งานที่ 4, 6)
2. ตัวยึดอภิธานศัพท์หายหรือเพี้ยนหลังแปล → ยังได้คำไทยจากอภิธานศัพท์ครบทุกคำ (งานที่ 3)
3. คำในอภิธานศัพท์ซ้อนกัน เช่น "oil" กับ "essential oil" → คำที่ยาวกว่าชนะ (งานที่ 3)
4. ชุดภาษายังไม่ได้ดาวน์โหลดและเครื่องออฟไลน์ → แจ้ง "ยังไม่ได้ดาวน์โหลดชุดภาษา ต้องต่ออินเทอร์เน็ตหนึ่งครั้ง" (งานที่ 5, 6)
5. จอที่มีหลายภาษาปนกัน (เช่น แชทจีนมีคำอังกฤษ) ในโหมดอัตโนมัติ → แต่ละบล็อกถูกแปลจากภาษาของตัวเอง (งานที่ 2, 4)

---

### Task 1: โครง repo, โมดูล `core`, และ CI ที่รันทดสอบ

**Files:**
- Create: `settings.gradle.kts`, `build.gradle.kts`, `gradle/libs.versions.toml`, Gradle wrapper, `.gitignore`
- Create: `core/build.gradle.kts` (plugin `kotlin("jvm")`, JUnit 5, kotlinx-coroutines-core + test)
- Create: `core/src/main/kotlin/th/co/scentandsense/screentranslator/core/Model.kt`
- Create: `.github/workflows/ci.yml`, `README.md` (ไทย), `docs/design.md` (คัดลอก spec)
- Test: `core/src/test/kotlin/.../ModelTest.kt`

**Interfaces:**
- Produces (ใน `Model.kt`):
  - `enum class Lang(val bcp47: String) { EN("en"), ZH("zh"), JA("ja") }`
  - `data class Box(val left: Int, val top: Int, val right: Int, val bottom: Int)`
  - `data class TextBlock(val text: String, val box: Box)`
  - `data class TranslatedBlock(val source: TextBlock, val lang: Lang, val thai: String)`

- [ ] **Step 1:** เขียน `ModelTest.langCodes`: `Lang.ZH.bcp47 == "zh"`, `Lang.entries.size == 3`
- [ ] **Step 2:** รัน `./gradlew :core:test` — คาดว่า FAIL (ยังไม่มี `Lang`)
- [ ] **Step 3:** สร้างโครง Gradle และ `Model.kt` ตาม Interfaces
- [ ] **Step 4:** รัน `./gradlew :core:test` — คาดว่า PASS
- [ ] **Step 5:** `ci.yml`: เมื่อ push และ pull_request รัน `./gradlew :core:test` บน ubuntu-latest, JDK 17
- [ ] **Step 6:** Commit "Scaffold project with core module and CI"

### Task 2: เดาภาษาจากตัวอักษร

**Files:**
- Create: `core/src/main/kotlin/.../core/LangGuess.kt`
- Test: `core/src/test/kotlin/.../LangGuessTest.kt`

**Interfaces:**
- Produces: `object LangGuess { fun guess(text: String): Lang? }`

กฎ: นับเฉพาะตัวอักษร (ไม่นับตัวเลข วรรคตอน ช่องว่าง) มีฮิรางานะหรือคาตากานะอย่างน้อย 1 ตัว → `JA`; ไม่มีคานะแต่มีอักษรจีน (CJK Unified) ≥ 30% ของตัวอักษร → `ZH`; อักษรละตินเป็นส่วนใหญ่ → `EN`; ไม่มีตัวอักษรเลย หรือเป็นอักษรอื่น (เช่น ไทย) → `null`

- [ ] **Step 1:** เขียนทดสอบ:
  - `guess("Please send the quotation") == Lang.EN`
  - `guess("请发送报价单") == Lang.ZH`
  - `guess("請發送報價單") == Lang.ZH`
  - `guess("見積書を送ってください") == Lang.JA`
  - `guess("見積書 PDF を送付") == Lang.JA`
  - `guess("MOQ 500 公斤，交期30天") == Lang.ZH`
  - `guess("12:30 / 45%") == null`
  - `guess("กรุณาส่งใบเสนอราคา") == null`
  - `guess("") == null`
- [ ] **Step 2:** รัน `./gradlew :core:test --tests '*LangGuessTest'` — FAIL
- [ ] **Step 3:** เขียน `LangGuess.guess` ตามกฎ
- [ ] **Step 4:** รันซ้ำ — PASS
- [ ] **Step 5:** Commit "Add script-based language guess"

### Task 3: อภิธานศัพท์ — CSV และการบังคับคำแปล

**Files:**
- Create: `core/src/main/kotlin/.../core/Glossary.kt`, `.../core/GlossaryCsv.kt`
- Test: `core/src/test/kotlin/.../GlossaryTest.kt`, `.../GlossaryCsvTest.kt`

**Interfaces:**
- Produces:
  - `data class GlossaryEntry(val source: String, val thai: String, val lang: Lang)`
  - `class Glossary(entries: List<GlossaryEntry>)`
    - `fun split(text: String, lang: Lang): List<Piece>`
    - `sealed interface Piece { data class Free(val text: String) : Piece; data class Term(val thai: String) : Piece }`
  - `object GlossaryCsv { fun parse(csv: String): ParseResult; fun format(entries: List<GlossaryEntry>): String }`
  - `data class ParseResult(val entries: List<GlossaryEntry>, val badLines: List<Int>)`

วิธีบังคับคำแปล (ตัดสินแล้ว แทนตัวยึดใน spec ข้อ 7 เพราะตัวยึดเพี้ยนได้เมื่อผ่านตัวแปล): ตัดข้อความที่ตำแหน่งคำในอภิธานศัพท์ แปลเฉพาะชิ้น `Free` แล้วต่อกลับกับคำไทยของ `Term` คำไทยจากอภิธานศัพท์จึงไม่ผ่านตัวแปลเลย

กฎ `split`: ใช้เฉพาะรายการที่ `lang` ตรง; อังกฤษไม่สนตัวพิมพ์เล็กใหญ่และต้องตรงทั้งคำ (ขอบคำ); จีน/ญี่ปุ่นตรงแบบ substring; คำที่ยาวกว่าชนะ; ชิ้น `Free` ที่ว่างไม่ถูกส่งออก

รูปแบบ CSV: หัวตาราง `lang,source,thai`; `lang` เป็น `en|zh|ja`; รองรับเครื่องหมายคำพูดคู่และ `""`; รองรับ BOM; บรรทัดว่างข้าม; บรรทัดที่ผิดเก็บเลขบรรทัด (เริ่มที่ 1 นับหัวตาราง) ใน `badLines` และไม่หยุดทั้งไฟล์

- [ ] **Step 1:** เขียน `GlossaryTest`:
  - รายการ `("essential oil","น้ำมันหอมระเหย",EN)`, `("oil","น้ำมัน",EN)`; `split("Essential Oil and oil blend", EN)` == `[Term("น้ำมันหอมระเหย"), Free(" and "), Term("น้ำมัน"), Free(" blend")]`
  - `split("boiling point", EN)` == `[Free("boiling point")]` (ไม่จับ "oil" กลางคำ)
  - รายการ `("香精","หัวน้ำหอม",ZH)`; `split("这款香精的报价", ZH)` == `[Free("这款"), Term("หัวน้ำหอม"), Free("的报价")]`
  - รายการ ZH ไม่มีผลกับ `split(..., JA)`
  - อภิธานศัพท์ว่าง → `[Free(text)]`; ข้อความว่าง → `[]`
- [ ] **Step 2:** เขียน `GlossaryCsvTest`:
  - `parse("lang,source,thai\nen,top note,โน้ตบน\nzh,香精,หัวน้ำหอม\n")` ได้ 2 รายการ `badLines` ว่าง
  - `parse("lang,source,thai\nen,\"musk, white\",\"มัสก์ \"\"ขาว\"\"\"\n")` ได้ source `musk, white` และ thai `มัสก์ "ขาว"`
  - `parse("lang,source,thai\nfr,eau,น้ำ\nen,onlytwo\n\nja,香料,สารให้กลิ่น\n")` ได้ 1 รายการ `badLines == [2, 3]`
  - `parse(format(entries)).entries == entries` สำหรับรายการที่มีจุลภาคและเครื่องหมายคำพูด
- [ ] **Step 3:** รัน `./gradlew :core:test` — FAIL
- [ ] **Step 4:** เขียน `Glossary` และ `GlossaryCsv`
- [ ] **Step 5:** รันซ้ำ — PASS
- [ ] **Step 6:** Commit "Add glossary splitting and CSV import/export"

### Task 4: สายงานแปล

**Files:**
- Create: `core/src/main/kotlin/.../core/Translator.kt`, `.../core/TranslatePipeline.kt`
- Test: `core/src/test/kotlin/.../TranslatePipelineTest.kt`

**Interfaces:**
- Consumes: `Lang`, `TextBlock`, `TranslatedBlock` (Task 1); `LangGuess.guess` (Task 2); `Glossary.split`, `Piece` (Task 3)
- Produces:
  - `interface Translator { suspend fun translate(text: String, from: Lang): String }`
  - `class ModelNotReadyException(val lang: Lang) : Exception()`
  - `class TranslatePipeline(private val translator: Translator, private val glossary: Glossary)`
    - `suspend fun run(blocks: List<TextBlock>, forced: Lang?): PipelineResult`
  - `data class PipelineResult(val translated: List<TranslatedBlock>, val skipped: Int)`

กฎ: `forced == null` คือโหมดอัตโนมัติ ใช้ `LangGuess` ต่อบล็อก; บล็อกที่เดาได้ `null` ไม่แปลและนับใน `skipped`; ชิ้น `Free` ที่มีแต่ช่องว่างหรือวรรคตอนไม่ส่งให้ตัวแปล คงไว้ตามเดิม; ลำดับผลลัพธ์ตรงกับลำดับบล็อกเข้า; `ModelNotReadyException` จากตัวแปลถูกส่งต่อ ไม่กลืน

- [ ] **Step 1:** เขียนทดสอบด้วย `FakeTranslator` ที่คืน `"[$from:$text]"` และจดการเรียก:
  - บล็อก `"Please send"` + `"请发送"` โหมดอัตโนมัติ → `thai` เป็น `"[EN:Please send]"` และ `"[ZH:请发送]"`, `lang` เป็น `EN`, `ZH`
  - บล็อก `"12:30"` โหมดอัตโนมัติ → `translated` ว่าง `skipped == 1`
  - อภิธานศัพท์ `("香精","หัวน้ำหอม",ZH)`, บล็อก `"这款香精的报价"` → `thai == "[ZH:这款]หัวน้ำหอม[ZH:的报价]"`
  - บล็อกที่เป็นคำในอภิธานศัพท์ทั้งบล็อก → ตัวแปลไม่ถูกเรียกเลย
  - `forced = Lang.JA` กับบล็อก `"香料"` → `lang == JA`
  - รายการบล็อกว่าง → `PipelineResult(emptyList(), 0)`
  - ตัวแปลโยน `ModelNotReadyException(Lang.ZH)` → `run` โยนต่อ
- [ ] **Step 2:** รัน `./gradlew :core:test --tests '*TranslatePipelineTest'` — FAIL
- [ ] **Step 3:** เขียน `Translator.kt` และ `TranslatePipeline.run`
- [ ] **Step 4:** รันซ้ำ — PASS
- [ ] **Step 5:** Commit "Add translation pipeline with glossary enforcement"

### Task 5: โมดูล `app` — ต่อ ML Kit และการเตรียมชุดภาษา

**Files:**
- Create: `app/build.gradle.kts`, `app/src/main/AndroidManifest.xml`
- Create: `app/src/main/kotlin/.../app/mlkit/MlKitTextReader.kt`, `MlKitTranslator.kt`, `ModelSetup.kt`
- Create: `app/src/main/kotlin/.../app/RunLog.kt`
- Modify: `settings.gradle.kts` (เพิ่ม `:app`), `gradle/libs.versions.toml`, `.github/workflows/ci.yml`
- Test: `app/src/test/kotlin/.../RunLogTest.kt`

**Interfaces:**
- Consumes: `Translator`, `ModelNotReadyException`, `TextBlock`, `Box`, `Lang`
- Produces:
  - `class MlKitTextReader { suspend fun read(bitmap: Bitmap, forced: Lang?): List<TextBlock> }` — `forced == null` ใช้ตัวอ่าน Chinese และ Japanese ทั้งคู่กับตัวอ่าน Latin แล้วรวมผล: ต่อบล็อกที่กรอบซ้อนกันเกินครึ่ง เลือกผลที่ `LangGuess` ไม่เป็น `null` และข้อความยาวกว่า
  - `class MlKitTranslator : Translator` — โยน `ModelNotReadyException` ถ้าชุดภาษายังไม่อยู่ในเครื่อง ห้ามเริ่มดาวน์โหลดเองระหว่างแปล
  - `class ModelSetup { suspend fun status(): Map<String, Boolean>; fun download(): Flow<SetupProgress> }` — ชุดที่ต้องมี: `th`, `zh`, `ja` (`en` มีในตัว); ดาวน์โหลดได้ทั้ง Wi-Fi และมือถือ
  - `class RunLog(private val now: () -> Long) { fun step(name: String, ms: Long, blocks: Int? = null); fun error(name: String, cause: Throwable); fun export(): String }` — `error` เก็บเฉพาะชื่อคลาสของ exception ไม่เก็บ message (message อาจมีข้อความจากภาพ); เก็บสูงสุด 500 บรรทัดล่าสุด

Manifest: สิทธิ์ `INTERNET` เท่านั้น; `android:allowBackup="false"`; ตัวอ่านตัวอักษรใช้ artifact แบบ bundled ทั้งสามตัว (ไม่ใช่แบบดาวน์โหลดผ่าน Play services)

- [ ] **Step 1:** เขียน `RunLogTest`: `error("translate", IllegalStateException("香精 secret"))` แล้ว `export()` มี `IllegalStateException` และไม่มี `香精`; ใส่ 600 บรรทัดแล้ว `export().lines().size == 500`
- [ ] **Step 2:** รัน `./gradlew :app:testDebugUnitTest` — FAIL
- [ ] **Step 3:** สร้างโมดูล `app`, `RunLog`, และคลาส ML Kit ทั้งสามตาม Interfaces
- [ ] **Step 4:** รัน `./gradlew :app:testDebugUnitTest :app:assembleDebug` — PASS และได้ APK
- [ ] **Step 5:** เพิ่มสองคำสั่งนั้นใน `ci.yml`
- [ ] **Step 6:** Commit "Add Android app module with ML Kit adapters"

### Task 6: หน้าจอทดลอง

**Files:**
- Create: `app/src/main/kotlin/.../app/MainActivity.kt`, `TrialViewModel.kt`, `ui/TrialScreen.kt`, `ui/SetupScreen.kt`, `ui/GlossaryScreen.kt`
- Create: `app/src/main/res/values/strings.xml`
- Modify: `AndroidManifest.xml` (intent-filter `ACTION_SEND` ชนิด `image/*`)
- Test: `app/src/test/kotlin/.../TrialViewModelTest.kt`

**Interfaces:**
- Consumes: `MlKitTextReader`, `TranslatePipeline`, `ModelSetup`, `GlossaryCsv`, `RunLog`
- Produces: `class TrialViewModel(reader: suspend (Bitmap, Lang?) -> List<TextBlock>, pipeline: TranslatePipeline, log: RunLog)` มี `val state: StateFlow<TrialState>` และ `fun translate(bitmap: Bitmap, forced: Lang?)`
  - `sealed interface TrialState { Idle; Working; Done(val rows: List<TranslatedBlock>, val skipped: Int, val totalMs: Long); Message(val text: String) }`

สิ่งที่ผู้ใช้เห็น:
- เปิดครั้งแรกหรือชุดภาษาไม่ครบ → หน้าตั้งค่า แสดงสถานะ `th`/`zh`/`ja` และปุ่ม "ดาวน์โหลดชุดภาษา" พร้อมความคืบหน้า
- หน้าหลัก: ปุ่ม "เลือกภาพแคปจอ" (Photo Picker ไม่ขอสิทธิ์คลังภาพ), ตัวเลือกภาษาต้นทาง `อัตโนมัติ / อังกฤษ / จีน / ญี่ปุ่น`, รายการผลลัพธ์เป็นคู่ ต้นฉบับ → คำแปลไทย แตะเพื่อคัดลอก, บรรทัดสรุป "แปล N บล็อก ข้าม M บล็อก ใช้เวลา X วินาที"
- แชร์ภาพจากแอพอื่นเข้ามา → เปิดหน้าหลักและแปลทันที
- เมนู: "อภิธานศัพท์" (รายการ, นำเข้า CSV, ส่งออก CSV; ถ้ามี `badLines` แจ้ง "ข้าม K บรรทัดที่รูปแบบไม่ถูกต้อง: บรรทัด …"), "ส่งออกบันทึกการทำงาน" (แชร์ข้อความจาก `RunLog.export()`)
- อภิธานศัพท์เก็บเป็นไฟล์ `glossary.csv` ในพื้นที่ส่วนตัวของแอพ

ข้อความคงที่ (ใช้ตามนี้):
- ไม่พบข้อความ: `ไม่พบข้อความในภาพนี้`
- ชุดภาษาไม่พร้อม: `ยังไม่ได้ดาวน์โหลดชุดภาษา ต้องต่ออินเทอร์เน็ตหนึ่งครั้ง`
- ข้อผิดพลาดอื่น: `แปลไม่สำเร็จ กรุณาลองใหม่ หรือส่งออกบันทึกการทำงาน`

ภาพที่ด้านยาวเกิน 4096 px ให้ย่อลงก่อนอ่าน; ทิ้ง bitmap (`recycle`) หลังอ่านเสร็จทั้งกรณีสำเร็จและล้มเหลว

- [ ] **Step 1:** เขียน `TrialViewModelTest` (reader และ translator ปลอม):
  - reader คืนรายการว่าง → `Message("ไม่พบข้อความในภาพนี้")`
  - reader คืนเฉพาะ `"12:30"` → `Message("ไม่พบข้อความในภาพนี้")`
  - translator โยน `ModelNotReadyException` → `Message("ยังไม่ได้ดาวน์โหลดชุดภาษา ต้องต่ออินเทอร์เน็ตหนึ่งครั้ง")`
  - reader โยน `RuntimeException` → `Message("แปลไม่สำเร็จ กรุณาลองใหม่ หรือส่งออกบันทึกการทำงาน")` และ `log.export()` มี `RuntimeException`
  - กรณีปกติ 2 บล็อก → `Done` มี 2 แถว `skipped == 0`
- [ ] **Step 2:** รัน `./gradlew :app:testDebugUnitTest` — FAIL
- [ ] **Step 3:** เขียน ViewModel และหน้าจอ
- [ ] **Step 4:** รัน `./gradlew :core:test :app:testDebugUnitTest :app:assembleDebug` — PASS
- [ ] **Step 5:** Commit "Add trial screen, setup screen and glossary import"

### Task 7: การส่งมอบ APK

**Files:**
- Create: `.github/workflows/release.yml`
- Modify: `app/build.gradle.kts` (signingConfig อ่านจากตัวแปรสภาพแวดล้อม), `README.md`

กฎ:
- `release.yml` ทำงานเมื่อ push tag `v*`: รันทดสอบ สร้าง APK release ที่เซ็นแล้ว แนบเข้า GitHub Release ของ tag นั้น ชื่อไฟล์ `screen-translator-<tag>.apk`
- กุญแจเซ็นมาจาก GitHub Secrets: `SIGNING_KEYSTORE_BASE64`, `SIGNING_KEYSTORE_PASSWORD`, `SIGNING_KEY_ALIAS`, `SIGNING_KEY_PASSWORD`; ห้ามมีไฟล์กุญแจหรือรหัสใน repo
- ถ้าไม่มี secrets ให้ workflow ล้มพร้อมข้อความชัดเจน ไม่ออก APK ที่ไม่ได้เซ็น
- `versionCode` มาจากจำนวน commit; `versionName` มาจาก tag
- README (ไทย): วิธีติดตั้ง APK บน Galaxy, วิธีตั้งค่าครั้งแรก, รายการทดสอบของ CEO ด้านล่าง, วิธีส่งบันทึกการทำงานกลับ
- การสร้างกุญแจและใส่ secrets เป็นขั้นตอนของเจ้าของ repo: เขียนคำสั่ง `keytool` และขั้นตอนใน README ไม่สร้างกุญแจให้

- [ ] **Step 1:** เพิ่ม signingConfig และ `release.yml`
- [ ] **Step 2:** รัน `./gradlew :app:assembleRelease` โดยไม่มีตัวแปรกุญแจ — คาดว่าล้มพร้อมข้อความว่าขาดกุญแจเซ็น
- [ ] **Step 3:** รันซ้ำด้วยกุญแจทดสอบชั่วคราวนอก repo — คาดว่าได้ APK และ `apksigner verify` ผ่าน
- [ ] **Step 4:** เขียน README
- [ ] **Step 5:** Commit "Add signed release workflow and install guide"

## รายการทดสอบของ CEO บน S27 Ultra (เกณฑ์รับงานชิ้นที่ 1)

1. ติดตั้ง APK และดาวน์โหลดชุดภาษาสำเร็จ
2. เปิดโหมดเครื่องบิน แล้วแปลภาพแคปจออังกฤษ จีน ญี่ปุ่น อย่างละ 3 ภาพจากงานจริง
3. เพิ่มคำในอภิธานศัพท์ 5 คำ แล้วคำไทยนั้นปรากฏในคำแปล
4. ให้คะแนนคำแปลแต่ละภาพ: ใช้งานได้ / พอเดาได้ / ใช้ไม่ได้ และส่งบันทึกการทำงานกลับ

ผู้สร้างรายงานกลับพร้อมตัวเลข: ขนาด APK, ขนาดชุดภาษาแต่ละภาษา, เวลาแปลต่อภาพจากบันทึก, สัดส่วนคะแนนของ CEO แยกตามภาษา จากนั้น CEO ตัดสินว่าจะไปต่องานชิ้นที่ 2 ด้วย ML Kit หรือเปลี่ยนตัวแปล
