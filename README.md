# Лаб 15 — Git workflow, PR review, CI

F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026 намар)

- **Овог нэр:** Б.Идэрбат
- **Оюутны код:** B242270075
- **GitHub:** [iderbat273](https://github.com/iderbat273)
- **Хувилбар:** ганцаарчилсан (Хэсэг 3-ын нөөц хувилбар: өөрийн review + AI review, `review-ai.md`)

`results/versions.txt`:

```
openjdk version "21.0.13.1" 2026-11-17
OpenJDK Runtime Environment (build 21.0.13.1+2-1-24.04.1-Ubuntu)
OpenJDK 64-Bit Server VM (build 21.0.13.1+2-1-24.04.1-Ubuntu, mixed mode, sharing)
Apache Maven 3.9.11 (3e54c93a704957b63ee3494413a2b544fd3d825b)
Maven home: /opt/maven
Java version: 21.0.13.1, vendor: Ubuntu, runtime: /usr/lib/jvm/java-21-openjdk-amd64
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "6.18.44-fc-v3140", arch: "amd64", family: "unix"
```

> Локал машин JDK 21 дээр `maven.compiler.release=17`-оор хөрвүүлсэн; CI нь Temurin JDK 17 ашигладаг.

Maven төсөл: энгийн тооны машин + гурван хаалгатай CI.

## CI-ийн хаалганууд (`mvn -B verify`)

1. **Checkstyle** — кодын хэв маяг (`checkstyle.xml`), зөрчил байвал шууд улаан
2. **Surefire** — нэгжийн тестүүд, нэг ч тест унавал улаан
3. **JaCoCo** — шугамын хамралт **80%-иас доош** бол улаан

## Локал ажиллуулах

```bash
mvn verify
```

## Ажлын урсгал

Шууд `main`-д push хийхгүй! Feature branch -> PR -> review -> CI ногоон -> merge.
Дэлгэрэнгүйг лабораторийн удирдамжаас харна уу.

## Review

PR бүрийг `review-checklist.md`-ээр шалгана.

---

# Тайлан

## Хэсэг 1: Хамгаалагдсан `main`

Ruleset `protect-main` (Settings → Rules → Rulesets), Enforcement: **Active**, Target: default branch (`main`), Bypass list: **хоосон**:

| Дүрэм | Тохиргоо |
|-------|----------|
| Restrict deletions | идэвхтэй |
| Block force pushes (`non_fast_forward`) | идэвхтэй |
| Require a pull request before merging | идэвхтэй, Required approvals: **0** (ганцаараа — GitHub автор өөрийн PR-ыг approve хийлгэдэггүй) |
| Require status checks to pass | **`build`** (GitHub Actions), Require branches to be up to date: идэвхтэй |

`main` руу шууд push хийхэд татгалзсан (`results/direct-push-rejected.txt`):

```
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
```

Үүний дараа локал commit-ийг `git reset --hard origin/main`-оор буцаасан.

## Хэсэг 2-3: PR #1 — `multiply`, `divide` + review

PR #1: https://github.com/iderbat273/-15-Git-workflow-PR-review-CI/pull/1 (squash merge, CI `build` ногоон)

- `multiply` — `Math.multiplyExact`, overflow үед `ArithmeticException`.
- `divide` — `b == 0` үед `IllegalArgumentException("0-д хуваах боломжгүй")`, `Integer.MIN_VALUE / -1` үед `ArithmeticException`, тэг рүү таслана (`divide(-7, 2) == -3`).
- Тест: multiply 4 (эерэг, 0, сөрөг, overflow), divide 4 (энгийн, `-7/2`, `assertThrows` 0-д хуваах + мессеж, `MIN_VALUE/-1`). Локал: `results/mvn-verify-pr1.txt` — `Tests run: 12, Failures: 0`.

Review-ийн олдворууд (PR #1-ийн мөрүүд дээрх inline сэтгэгдэл): эхний 4 нь AI review (`review-ai.md`), сүүлийн 2 нь өөрийн review:

| Олдвор | Checklist-ийн чиглэл | Авторын хариу |
|--------|----------------------|---------------|
| `Calculator.java:23` — `multiply(Integer.MAX_VALUE, 2)` overflow болж `-2` буцаана | 1. Зөв байдал | **Зассан** — `Math.multiplyExact` + `multiplyOverflowThrows` тест |
| `Calculator.java:35` — `divide(Integer.MIN_VALUE, -1)` нь `Integer.MIN_VALUE` буцаана | 1. Зөв байдал (BVA) | **Зассан** — тусгай шалгалт + `divideMinValueByMinusOneThrows` тест (`Math.divideExact` нь Java 18+) |
| `Calculator.java:33` — `ArithmeticException` илүү тохирох биш үү? | 5. Дизайн | **Няцаасан** — даалгаврын TODO `IllegalArgumentException`-ийг шаардсан; `b = 0` бол буруу аргумент |
| `CalculatorTest.java:70` — `divide(0, 0)`, `divide(-5, 0)`-г ч тестлэх | 2. Тестүүд | **Няцаасан** (худал дохио) — `b == 0` салаа `a`-аас хамааралгүй, ижил эквивалент анги |
| `CalculatorTest.java:70` — `divide(7, -2)` (хуваагч сөрөг) тестлээгүй *(өөрийн review)* | 2. Тестүүд | **Няцаасан** — `-7/2` тест тэг рүү таслалтыг шалгасан; `7/-2` нь ижил эквивалент анги |
| `Calculator.java:27` — `multiplyExact`-ийн overflow зан төлөв javadoc-д ойлгомжтой юу? *(өөрийн review)* | 3. Уншигдах байдал | **Зөвшөөрсөн, өөрчлөлт шаардлагагүй** — `@throws ArithmeticException` мөр үүнийг тодорхой илэрхийлсэн |

## Хэсэг 4: PR #2 — улаан CI-ийг зориуд үзэх

PR #2: https://github.com/iderbat273/-15-Git-workflow-PR-review-CI/pull/2 (squash merge)

| Commit | CI `build` | Локал лог |
|--------|-----------|-----------|
| `feat: percent (deliberately bad)` | ❌ failure — Checkstyle | `results/pr2-1-checkstyle.txt` |
| `style: fix percentOf naming, braces and operator spacing` | ❌ failure — JaCoCo | `results/pr2-2-coverage.txt` |
| `test: cover percentOf including b == 0 branch` | ✅ success | `results/pr2-3-green.txt` |

**1-р commit — Checkstyle (6 зөрчил):**

```
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[46,19] (naming) MethodName: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[47,9] (blocks) NeedBraces: 'if' construct must use '{}'s.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[48,17] (whitespace) WhitespaceAround: '*' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[48,17] (whitespace) WhitespaceAround: '*' is not preceded with whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[48,23] (whitespace) WhitespaceAround: '/' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[48,23] (whitespace) WhitespaceAround: '/' is not preceded with whitespace.
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-checkstyle-plugin:3.3.1:check (checkstyle-check) on project lab15-review-ci: You have 6 Checkstyle violations.
```

**2-р commit — JaCoCo:**

```
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.75, but expected minimum is 0.80
[ERROR] Failed to execute goal org.jacoco:jacoco-maven-plugin:0.8.12:check (coverage-check) on project lab15-review-ci: Coverage checks have not been met.
```

Удирдамжид 0.70 гэж байсан ч PR #1-ийн review-ээр overflow-ийн шалгалтын мөрүүд (тесттэй) нэмэгдсэн тул нийт хамрагдсан мөрийн тоо өсч 0.75 болсон — гэхдээ 0.80-аас доош тул хаалга мөн л унав.

**3-р commit — ногоон:** `You have 0 Checkstyle violations.`, `Tests run: 15, Failures: 0, Errors: 0, Skipped: 0`, `All coverage checks have been met.`, `BUILD SUCCESS`.

**Яагаад эхний логт JaCoCo гараагүй вэ?** Maven-ий lifecycle үе шатууд дарааллаар ажиллана: `validate → compile → test → package → verify`. Checkstyle-ийн `check` goal `validate` үе шатанд холбогдсон тул хамгийн түрүүнд ажиллаж, зөрчил олмогц build зогсоно. JaCoCo-гийн `check` нь `verify` үе шатанд байдаг тул тэр үед хүрэлгүй, түүний мөр логт огт гараагүй. Хаалгуудыг нэг нэгээр нь засахад л дараагийн хаалга харагдав.

## Дүгнэлт

Review нь CI огт барьж чадахгүй зүйлсийг олсон: `multiply`, `divide`-ын `int` overflow нь Checkstyle-ыг давж, тестүүд ногоон, хамралт 100%-д ойр байсан ч хилийн утга (`Integer.MAX_VALUE`, `Integer.MIN_VALUE / -1`) дээр чимээгүй буруу үр дүн өгч байв — үүнийг BVA сэтгэлгээтэй хүн/AI л олно. Харин CI хүний нүдэнд амархан алдагддаг механик зүйлсийг алдаагүй барьсан: `a*100.0/b` дахь дөрвөн зайны зөрчил, `{}`-гүй `if`, мөн тестгүй гурван мөрийн улмаас хамралт 0.75 болсныг. Review-ийн 4 олдвороос 1 нь худал дохио (25%) байсан нь Лекц 15-ын тоотой таарсан тул олдвор бүрийг "үнэхээр асуудал мөн үү" гэж шүүх шаардлагатайг батлав. PR бүр жижиг (100 мөрөөс бага) байсан тул review, засвар, CI-ийн эргэлт хэдхэн минутад дууссан нь "жижиг PR, түргэн эргэлт" зарчим ажилладгийг харуулав. Хамгаалагдсан `main` нь өөрийгөө ч гэсэн буруу кодыг шууд оруулахаас сэргийлж, улаан CI-тай PR-ын merge товч түгжигдсэн байсан. Энэ процессыг (feature branch + PR тайлбар + CI хаалга) курсын төслүүддээ, ялангуяа багаар ажиллахдаа хэрэглэнэ.

## Нэмэлт даалгавар: AI review-ийн харьцуулалт

`review-ai.md`-д AI-ийн 4 олдвор, шийдвэр бүрийн үндэслэлтэйгээр хадгалагдсан. Ганцаараа ажилласан тул хамтрагчийн review байхгүй бөгөөд AI-ийн олдворыг өөрөө шүүсэн. AI хоёр бодит overflow алдааг олсон нь starter-ийн TODO болон анхны тестүүдээс давсан хилийн утгууд байв. Дөрвөн олдвороос нэг нь (0-д хуваах нэмэлт тест) худал дохио байсан — 25%, Лекц 15-ын ~25%-тай яг таарсан. Нэг олдвор нь техникийн хувьд үндэслэлтэй ч даалгаврын шаардлагатай зөрчилдсөн тул AI контекстгүйгээр санал гаргадаг нь харагдав; иймд AI-г эхний шүүлтүүр болгоод эцсийн шийдвэрийг хүн гаргах нь зөв.

