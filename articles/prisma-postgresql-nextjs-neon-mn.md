---
title: Next.js дээр Prisma болон PostgreSQL (Neon) ашиглах заавар
category: Articles
author: Temuulen
---

# Next.js дээр Prisma болон PostgreSQL (Neon) ашиглах - Анхан шатны заавар

Next.js төсөл дээрээ Prisma (database-тай ажиллах tool) болон PostgreSQL (database) ашиглаж сурах заавар. Database-ийн туршлага огт шаардлагагүй!

---

## Бид юу ашиглах гэж байна?

Эхлэхийн өмнө ашиглах tool бүрийн талаар ойлгоцгооё:

### Prisma гэж юу вэ?

Prisma-г JavaScript код болон database-ийн хоорондох орчуулагч гэж төсөөлөөд үз. Та SQL query бичихийн оронд энгийн JavaScript код бичээд `prisma.user.findMany()` гэвэл Prisma бүгдийг өөрөө хийж өгнө.

**Яагаад Prisma ашиглах вэ?**
- SQL сурах шаардлагагүй, JavaScript дээр л бичнэ
- Code editor дээрээ автоматаар санал авна (auto-complete)
- Код ажиллахаас өмнө алдаа олж харуулна
- TypeScript-тэй ашиглахад маш сайн type safety өгнө

### PostgreSQL гэж юу вэ?

PostgreSQL (эсвэл "Postgres") бол database юм. Өөрөөр хэлбэл таны app-ийн өгөгдлийг (хэрэглэгчид, постууд, бүтээгдэхүүн гэх мэт) хадгалах газар. Excel spreadsheet шиг л гэхэд илүү хүчирхэг, найдвартай.

**Яагаад PostgreSQL вэ?**
- Маш найдвартай, тогтвортой
- Instagram, Spotify зэрэг томоохон компаниуд ашигладаг
- Төвөгтэй өгөгдлийн хамаарлыг сайн зохицуулна
- Үнэгүй бөгөөд open-source

### Neon гэж юу вэ?

Neon бол таны PostgreSQL database-г cloud дээр байршуулдаг үйлчилгээ. Компьютер дээрээ database суулгах шаардлагагүй, Neon бүгдийг хийж өгнө.

**Яагаад Neon ашиглах вэ?**
- Тохиргоо хийх шаардлагагүй - хэдхэн секундын дотор database авна
- Үнэгүй tier байдаг (сурахад маш тохиромжтой)
- App-тай хамт автоматаар томордог
- Орчин үеийн serverless app-уудад зориулагдсан

---

## Алхам 1: Neon Database үүсгэх

**1. Neon дээр бүртгүүлэх:**
- https://neon.tech руу орно
- "Sign Up" дарна (үнэгүй!)
- Бүртгэл үүсгэнэ

**2. Шинэ төсөл үүсгэх:**
- "Create Project" дарна
- Нэр өгнө (жишээ нь: "my-blog")
- Өөрт ойрхон region сонгоно
- "Create" дарна

**3. Connection string авах:**
- Төсөл үүсгэсний дараа connection string харагдана
- Ийм байдалтай байна: `postgresql://user:password@host.neon.tech/dbname`
- Энийг хуулна - удахгүй хэрэг болно!

---

## Алхам 2: Next.js төсөл дээрээ Prisma суулгах

Terminal-аа нээгээд Next.js төслийнхөө folder руу орж ингэж ажиллуулна:

```bash
# Prisma CLI суулгах (database удирдахад хэрэглэх tool)
npm install -D prisma

# Prisma Client суулгах (code-оос database query хийхэд хэрэглэх tool)
npm install @prisma/client

# PostgreSQL adapter суулгах (Neon-тэй ажиллахад маш чухал!)
npm install @prisma/adapter-pg
```

**Бид яг юу суулгасан бэ?**
- `prisma`: Database-ийн table үүсгэх, удирдах command-line tool
- `@prisma/client`: Next.js код дотроос database query хийх library
- `@prisma/adapter-pg`: PostgreSQL/Neon-тэй илүү сайн ажиллахад хэрэгтэй adapter (бүх зүйл дотроо байдаг)

---

## Алхам 3: Prisma эхлүүлэх

Terminal дээр энэ командыг ажиллуулна:

```bash
npx prisma init
```

**Юу болсон бэ?**
Энэ команд 2 файл үүсгэсэн:
1. `prisma/schema.prisma` - Энд app-ийн юу хадгалахыг тодорхойлно (хэрэглэгчид, постууд гэх мэт)
2. `.env` - Энд нууц мэдээлэл хадгална (database password гэх мэт)

### VS Code Extension суулгах (Маш чухал!)

Schema файлтай ажиллахын өмнө Prisma extension суулгах хэрэгтэй:

**Хэрхэн суулгах:**
1. VS Code дээр Extensions-руу орно (Ctrl/Cmd + Shift + X)
2. "Prisma" гэж хайна
3. "Prisma" extension суулгана (Prisma-аас гаргасан албан ёсны extension)

**Юу өгдөг вэ:**
- **Syntax highlighting**: Schema файл өнгөөр ялгарна (уншихад хялбар болно)
- **Auto-formatting**: Prisma-н өөрийн Prettier байдаг - файл автоматаар цэгцтэй болно
- **Auto-complete**: Бичиж байхад санал өгнө
- **Error checking**: Алдаа шалгаад анхааруулна
- **Jump to definition**: Field дээр дарахад холбоотой газар очино

**Хэрэглэх:**
- Schema файл засахад автоматаар ажиллана
- Format хийх: `Shift + Alt + F` (Windows/Linux) эсвэл `Shift + Option + F` (Mac)
- Файл хадгалахад автоматаар format хийгдэнэ

---

## Алхам 4: Neon Database-д холбогдох

Шинээр үүссэн `.env` файлыг нээгээд агуулгыг Neon-ээс авсан connection string-ээр солино:

```env
# Энийг ТАН Neon connection string-ээр солино
DATABASE_URL="postgresql://user:password@ep-xxx.neon.tech/dbname?sslmode=require"
```

**Анхаарах:** Энэ файлыг хэнд ч битгий өгөөрэй эсвэл GitHub дээр битгий upload хийгээрэй! Database-ийн нууц үг агуулсан байдаг.

---

## Алхам 5: Database Schema тодорхойлох

Schema гэдэг бол database-ийн зураг төсөл гэж ойлгож болно. Энгийн blog үүсгэе - User болон Post-той.

`prisma/schema.prisma` файлыг нээгээд агуулгыг солино:

```prisma
// Энэ нь Prisma-д JavaScript код үүсгэж өгөхийг хэлж байна
generator client {
  provider = "prisma-client-js"
  previewFeatures = ["driverAdapters"]  // Adapter ашиглах боломжтой болгоно
}

// Энэ нь Prisma-д PostgreSQL ашиглах, хаанаас олохыг хэлж байна
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// User бол пост бичдэг хүн
model User {
  id        String   @id @default(cuid())  // Хэрэглэгч бүрийн давтагдашгүй ID
  email     String   @unique               // Email давтагдахгүй байх ёстой
  name      String?                        // Нэр заавал биш (? нь заавал биш гэсэн үг)
  posts     Post[]                         // Хэрэглэгч олон пост байж болно
  createdAt DateTime @default(now())       // Хэзээ үүссэн
  updatedAt DateTime @updatedAt            // Хамгийн сүүлд хэзээ өөрчлөгдсөн
}

// Post бол хэрэглэгчийн бичсэн нийтлэл
model Post {
  id        String   @id @default(cuid())  // Пост бүрийн давтагдашгүй ID
  title     String                         // Гарчиг (заавал байх ёстой)
  content   String?                        // Агуулга (заавал биш)
  published Boolean  @default(false)       // Нийтлэгдсэн үү? (default: үгүй)
  author    User     @relation(fields: [authorId], references: [id])  // Хэн бичсэн
  authorId  String                         // Зохиогчийн ID
  createdAt DateTime @default(now())       // Хэзээ үүссэн
  updatedAt DateTime @updatedAt            // Хамгийн сүүлд хэзээ өөрчлөгдсөн

  @@index([authorId])  // Зохиогчоор пост хайхад хурдыг нэмэгдүүлнэ
}
```

**Schema-г ойлгоцгооё:**
- `model User`, `model Post` нь database дээр 2 table үүсгэнэ
- Field бүр нь Excel-ийн багана шиг (id, email, name гэх мэт)
- `@id` нь энэ field давтагдашгүй ID гэсэн үг
- `@unique` нь 2 бичлэг ижил утга байж болохгүй гэсэн үг
- `@default()` нь утга өгөөгүй бол default утга өгнө
- `posts Post[]` гэх relation нь User-ийг тэдний Post-уудтай холбоно

---

## Алхам 6: Database Table үүсгэх

Одоо Neon дээр эдгээр table-уудыг үүсгэе:

```bash
npx prisma migrate dev --name init
```

**Энэ нь юу хийж байна вэ?**
1. Schema файлыг уншина
2. Neon database дээр User болон Post table үүсгэнэ
3. Prisma Client код үүсгэнэ (database query хийж чадахын тулд)
4. **TypeScript type-ууд автоматаар үүснэ** (энэ нь маш чухал!)

Амжилттай болсон үед мессеж харагдана!

### TypeScript Type Generation - Том давуу тал!

Prisma-ын хамгийн сайн зүйлсийн нэг бол schema-аас автоматаар TypeScript type үүсгэдэг явдал юм.

**Юу үүсдэг вэ:**
```typescript
// Эдгээр type-ууд автоматаар үүснэ, та бичих хэрэггүй!

// User type
type User = {
  id: string;
  email: string;
  name: string | null;
  createdAt: Date;
  updatedAt: Date;
}

// Post type
type Post = {
  id: string;
  title: string;
  content: string | null;
  published: boolean;
  authorId: string;
  createdAt: Date;
  updatedAt: Date;
}
```

**Хэрхэн ашиглах:**
```typescript
import { prisma } from '@/lib/db';
import type { User, Post } from '@prisma/client';

// Function дээр type ашиглах
async function getUserById(id: string): Promise<User | null> {
  return await prisma.user.findUnique({ where: { id } });
}

// Variable дээр type ашиглах
const user: User = await prisma.user.create({
  data: {
    email: 'test@example.com',
    name: 'Test User',
  },
});

// Auto-complete ажиллана!
console.log(user.email);  // ✅ Code editor танд field-үүдийг харуулна
console.log(user.password); // ❌ Алдаа - password field байхгүй гэдгийг мэднэ
```

**Давуу талууд:**

1. **Auto-complete (Code санал)**
   - Field нэр бичихэд автоматаар санал гарна
   - Алдаа хийх боломжгүй

2. **Type Safety (Алдаа илрүүлэлт)**
   - Байхгүй field ашиглах гэвэл код ажиллахаас өмнө анхааруулна
   - Буруу type өгвөл алдаа заана

3. **Refactoring хялбар**
   - Schema өөрчилвөл type-ууд автоматаар шинэчлэгдэнэ
   - Code-ын бүх газар алдаа гарч, засах газраа харуулна

4. **Documentation үнэгүй**
   - Type үзэхэд юу байгааг шууд харна
   - Documentation тусдаа бичих шаардлагагүй

**Жишээ - Relation type авах (include ашиглахад):**
```typescript
import { Prisma } from '@prisma/client';

// 1-р арга: Prisma utility type ашиглах (ЗӨВЛӨМЖ!)
type UserWithPosts = Prisma.UserGetPayload<{
  include: { posts: true };
}>;

// 2-р арга: User & Post[] (энгийн харагдах ч бүрэн зөв биш)
type UserWithPostsSimple = User & {
  posts: Post[];
};

// Function дээр ашиглах
async function getUserWithPosts(id: string): Promise<UserWithPosts | null> {
  return await prisma.user.findUnique({
    where: { id },
    include: { posts: true },
  });
}

// Ашиглах
const user = await getUserWithPosts('user-id');
if (user) {
  console.log(user.name);           // ✅ User field
  console.log(user.posts.length);   // ✅ Posts array
  user.posts.forEach(post => {
    console.log(post.title);        // ✅ Post field
  });
}
```

**Төвөгтэй include type:**
```typescript
// Олон relation include хийх
type UserWithPostsAndComments = Prisma.UserGetPayload<{
  include: {
    posts: {
      include: {
        comments: true,  // Nested include
      },
    },
  };
}>;

// Select болон include хамтад нь
type UserBasicWithPosts = Prisma.UserGetPayload<{
  select: {
    id: true,
    email: true,
    posts: {
      select: {
        id: true,
        title: true,
      },
    },
  };
}>;

// Ашиглах
const user: UserBasicWithPosts = await prisma.user.findUnique({
  where: { id: 'user-id' },
  select: {
    id: true,
    email: true,
    posts: {
      select: {
        id: true,
        title: true,
      },
    },
  },
});

// Type зөв ажиллана
console.log(user.email);        // ✅ Байна
console.log(user.posts[0].title); // ✅ Байна
console.log(user.name);         // ❌ Алдаа - select хийгээгүй
console.log(user.posts[0].content); // ❌ Алдаа - select хийгээгүй
```

**Partial type-ууд:**
```typescript
// Зарим field ашиглах
import type { Prisma } from '@prisma/client';

// Зөвхөн id, email авах
type UserBasic = Prisma.UserGetPayload<{
  select: { id: true; email: true };
}>;

// Function parameter дээр ашиглах
function sendEmail(user: UserBasic) {
  // user дээр зөвхөн id, email байна
  console.log(user.email);
  // console.log(user.name); // ❌ Алдаа - name select хийгээгүй
}
```

**Анхаар:** Schema өөрчлөх бүрт `npx prisma generate` ажиллуулж type-уудыг шинэчлэх хэрэгтэй. Migration хийхэд автоматаар ажиллана.

---

## Алхам 7: App дээрээ Prisma Client тохируулах

`lib/db.ts` гэсэн шинэ файл үүсгэнэ:

```typescript
import { PrismaClient } from '@prisma/client';
import { PrismaPg } from '@prisma/adapter-pg';
import { Pool } from '@prisma/adapter-pg';

// Development үед олон database холболт үүсгэхээс сэргийлнэ
const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined;
  pool: Pool | undefined;
};

// PostgreSQL connection pool үүсгэх
const pool = globalForPrisma.pool ?? new Pool({
  connectionString: process.env.DATABASE_URL,
});

// Adapter ашиглаж Prisma Client үүсгэх
const adapter = new PrismaPg(pool);

export const prisma = globalForPrisma.prisma ?? new PrismaClient({
  adapter,
  log: process.env.NODE_ENV === 'development'
    ? ['query', 'error', 'warn']
    : ['error'],
});

// Development үед global-д хадгалж олон холболт үүсгэхээс сэргийлнэ
if (process.env.NODE_ENV !== 'production') {
  globalForPrisma.prisma = prisma;
  globalForPrisma.pool = pool;
}
```

**Яагаад adapter ашигладаг вэ?**
- Neon зэрэг serverless database-тай илүү сайн ажилладаг
- Connection pooling автоматаар хийгддэг
- Performance илүү сайн байна
- Next.js-ийн serverless environment-д тохиромжтой
- Энэ pattern нь Neon-ийн баг зөвлөдөг арга

### Алдаа засах: Environment Variable ачаалагдахгүй байвал

Хэрэв "Environment variable not found: DATABASE_URL" гэсэн алдаа гарвал `.env` файлыг тусгайлан ачаалах хэрэгтэй байж магадгүй.

**Вариант 1: dotenv нэмэх** (environment variable ачаалагдахгүй байвал)

Эхлээд dotenv суулгана:

```bash
npm install dotenv
```

Дараа нь `lib/db.ts`-ээ засна:

```typescript
import { config } from 'dotenv';
import { PrismaClient } from '@prisma/client';

// .env файлаас environment variable-уудыг ачаална
config();

// Үлдсэн код өмнөх шигээ...
const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined;
};

export const prisma = globalForPrisma.prisma ?? new PrismaClient({
  log: process.env.NODE_ENV === 'development'
    ? ['query', 'error', 'warn']
    : ['error'],
});

if (process.env.NODE_ENV !== 'production') {
  globalForPrisma.prisma = prisma;
}
```

**Хэзээ хэрэгтэй вэ?**
- Next.js-ээс гадуур script ажиллуулахад (жишээ нь seed script)
- Зарим hosting орчин `.env` файл автоматаар ачаалдаггүй
- Тусдаа Node.js script дээр Prisma турших үед

**Хэзээ хэрэггүй вэ?**
- Next.js автоматаар `.env` файл ачаалдаг (API route, page-уудад)
- Ихэнх тохиолдолд энгийн setup-аар л хангалттай

---

## Алхам 8: Анхны API Route үүсгэх

Бүх хэрэглэгчдийг авах API route үүсгэе.

`app/api/users/route.ts` үүсгэнэ:

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { prisma } from '@/lib/db';

// Энэ нь /api/users руу ирсэн GET request-ийг боловсруулна
export async function GET() {
  try {
    // Prisma-д бүх хэрэглэгчдийг database-ээс авахыг хүснэ
    const users = await prisma.user.findMany({
      // Хэрэглэгч бүрийн постуудыг мөн авна
      include: {
        posts: true,
      },
      // Шинээс хуучин руу эрэмбэлнэ
      orderBy: {
        createdAt: 'desc',
      },
    });

    // Хэрэглэгчдийг JSON-ээр буцаана
    return NextResponse.json(users);
  } catch (error) {
    // Алдаа гарвал log хийгээд алдаа буцаана
    console.error('Failed to fetch users:', error);
    return NextResponse.json(
      { error: 'Failed to fetch users' },
      { status: 500 }
    );
  }
}

// Энэ нь /api/users руу ирсэн POST request-ийг боловсруулна (шинэ хэрэглэгч үүсгэх)
export async function POST(req: NextRequest) {
  try {
    // Request body-оос email болон нэр авна
    const { email, name } = await req.json();

    // Database дээр шинэ хэрэглэгч үүсгэнэ
    const user = await prisma.user.create({
      data: {
        email,
        name,
      },
    });

    // Шинэ хэрэглэгчийг 201 (Created) status-тай буцаана
    return NextResponse.json(user, { status: 201 });
  } catch (error) {
    console.error('Failed to create user:', error);
    return NextResponse.json(
      { error: 'Failed to create user' },
      { status: 500 }
    );
  }
}
```

**Энэ API-г яаж ашиглах вэ:**
- GET `http://localhost:3000/api/users` - Бүх хэрэглэгчдийг авна
- POST `http://localhost:3000/api/users` body-д `{ "email": "test@example.com", "name": "Test" }` өгөх - Шинэ хэрэглэгч үүсгэнэ

---

## Алхам 9: Post-уудын API Route үүсгэх

`app/api/posts/route.ts` үүсгэнэ:

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { prisma } from '@/lib/db';

// GET /api/posts - Бүх постыг авна
// GET /api/posts?authorId=123 - Тодорхой зохиогчийн постуудыг авна
export async function GET(req: NextRequest) {
  try {
    // URL дээр authorId байгаа эсэхийг шалгана (?authorId=123 гэх мэт)
    const { searchParams } = new URL(req.url);
    const authorId = searchParams.get('authorId');

    // Database-ээс постуудыг авна
    const posts = await prisma.post.findMany({
      // authorId өгсөн бол зөвхөн тэр зохиогчийн постуудыг авна
      where: authorId ? { authorId } : undefined,
      // Пост бүртэй зохиогчийн мэдээлэл авна
      include: {
        author: {
          select: {
            id: true,
            name: true,
            email: true,
          },
        },
      },
      // Шинээс хуучин руу эрэмбэлнэ
      orderBy: {
        createdAt: 'desc',
      },
    });

    return NextResponse.json(posts);
  } catch (error) {
    console.error('Failed to fetch posts:', error);
    return NextResponse.json(
      { error: 'Failed to fetch posts' },
      { status: 500 }
    );
  }
}

// POST /api/posts - Шинэ пост үүсгэх
export async function POST(req: NextRequest) {
  try {
    // Request-ээс постын мэдээлэл авна
    const { title, content, authorId, published } = await req.json();

    // Database дээр пост үүсгэнэ
    const post = await prisma.post.create({
      data: {
        title,
        content,
        authorId,
        published: published ?? false, // Өгөөгүй бол false
      },
      // Response дээр зохиогчийн мэдээлэл авна
      include: {
        author: true,
      },
    });

    return NextResponse.json(post, { status: 201 });
  } catch (error) {
    console.error('Failed to create post:', error);
    return NextResponse.json(
      { error: 'Failed to create post' },
      { status: 500 }
    );
  }
}
```

---

## Database-тай ажиллах үндсэн үйлдлүүд

### Өгөгдөл хайх (Уншиж авах)

```typescript
// БҮХ хэрэглэгчдийг авна
const allUsers = await prisma.user.findMany();

// Email-д "gmail" агуулсан хэрэглэгчдийг авна
const gmailUsers = await prisma.user.findMany({
  where: {
    email: {
      contains: 'gmail',
    },
  },
});

// Email-ээр НЭГ хэрэглэгч авна
const user = await prisma.user.findUnique({
  where: {
    email: 'john@example.com',
  },
});

// Хэрэглэгчийг постуудтай нь хамт авна
const userWithPosts = await prisma.user.findUnique({
  where: { id: 'some-id' },
  include: {
    posts: true, // Энэ хэрэглэгчийн бүх постуудыг авна
  },
});
```

**Аль нэгийг хэзээ ашиглах вэ:**
- `findMany()`: Олон бичлэг авна
- `findUnique()`: Unique field-ээр (email эсвэл id) НЭГ бичлэг авна
- `findFirst()`: Тохирох эхний бичлэгийг авна

### Өгөгдөл үүсгэх

```typescript
// НЭГ хэрэглэгч үүсгэх
const newUser = await prisma.user.create({
  data: {
    email: 'jane@example.com',
    name: 'Jane Doe',
  },
});

// Олон хэрэглэгч нэг дор үүсгэх
const newUsers = await prisma.user.createMany({
  data: [
    { email: 'user1@example.com', name: 'User 1' },
    { email: 'user2@example.com', name: 'User 2' },
  ],
});

// Пост үүсгээд байгаа хэрэглэгчтэй холбох
const post = await prisma.post.create({
  data: {
    title: 'Миний эхний пост',
    content: 'Сайн уу дэлхий!',
    author: {
      connect: { id: 'user-id-here' }, // Байгаа хэрэглэгчтэй холбоно
    },
  },
});
```

### Өгөгдөл засах

```typescript
// НЭГ хэрэглэгч засах
const updatedUser = await prisma.user.update({
  where: { id: 'user-id' },
  data: {
    name: 'Шинэ нэр',
  },
});

// Олон хэрэглэгч нэг дор засах
await prisma.user.updateMany({
  where: {
    email: {
      contains: 'test',
    },
  },
  data: {
    name: 'Test хэрэглэгч',
  },
});

// Засах эсвэл үүсгэх (upsert)
const user = await prisma.user.upsert({
  where: { email: 'john@example.com' },
  update: { name: 'John шинэчлэгдсэн' },      // Байвал ажиллана
  create: { email: 'john@example.com', name: 'John шинэ' }, // Байхгүй бол ажиллана
});
```

### Өгөгдөл устгах

```typescript
// НЭГ хэрэглэгч устгах
await prisma.user.delete({
  where: { id: 'user-id' },
});

// Олон хэрэглэгч устгах
await prisma.user.deleteMany({
  where: {
    email: {
      contains: 'test',
    },
  },
});
```

---

## Хэрэгтэй function-ууд тайлбартай

### Pagination (Хуудаслалт - 10 зүйл нэг хуудсанд)

```typescript
const page = 1; // Одоогийн хуудас
const itemsPerPage = 10; // Нэг хуудсанд хэдэн зүйл харуулах

const posts = await prisma.post.findMany({
  skip: (page - 1) * itemsPerPage, // Өмнөх хуудсуудын зүйлсийг алгасна
  take: itemsPerPage,               // Зөвхөн ийм хэмжээний зүйл авна
  orderBy: { createdAt: 'desc' },   // Шинээс хуучин руу
});

// Нийт постын тоог авч нийт хуудасны тоог тооцоолно
const totalPosts = await prisma.post.count();
const totalPages = Math.ceil(totalPosts / itemsPerPage);
```

**Жишээ:**
- 1-р хуудас: 0 алгасаад 10 авна (1-10 зүйл)
- 2-р хуудас: 10 алгасаад 10 авна (11-20 зүйл)
- 3-р хуудас: 20 алгасаад 10 авна (21-30 зүйл)

### Хайлт (Түлхүүр үгээр пост хайх)

```typescript
const searchTerm = 'javascript';

const posts = await prisma.post.findMany({
  where: {
    OR: [
      {
        title: {
          contains: searchTerm,
          mode: 'insensitive', // Том жижиг үсэг ялгахгүй (JavaScript = javascript)
        },
      },
      {
        content: {
          contains: searchTerm,
          mode: 'insensitive',
        },
      },
    ],
  },
});
```

**Энэ нь постуудыг хайна:**
- Гарчигт "javascript" байвал ЭСВЭЛ
- Агуулгад "javascript" байвал
- Том жижиг үсэг ялгахгүй (JAVASCRIPT = JavaScript = javascript)

### Transaction (Бүгдийг нь эсвэл юу ч үгүй)

Заримдаа олон зүйл хамтад нь хийх хэрэгтэй болдог. Нэг нь амжилтгүй болвол бүгдийг нь буцаана.

```typescript
// Хэрэглэгч болон тэдний эхний постыг хамтад нь үүсгэх
const result = await prisma.$transaction(async (tx) => {
  // Алхам 1: Хэрэглэгч үүсгэх
  const user = await tx.user.create({
    data: {
      email: 'newuser@example.com',
      name: 'Шинэ хэрэглэгч',
    },
  });

  // Алхам 2: Тэдний эхний постыг үүсгэх
  const post = await tx.post.create({
    data: {
      title: 'Миний эхний пост',
      authorId: user.id,
    },
  });

  return { user, post };
});
```

**Яагаад transaction ашиглах вэ?**
Хэрэв пост үүсгэх амжилтгүй болвол хэрэглэгч ч үүсэхгүй. Ингэснээр өгөгдөл тань тууштай байна.

---

## Санаж байх команд-ууд

`package.json`-ийн "scripts" хэсэгт эдгээрийг нэмнэ:

```json
{
  "scripts": {
    "db:generate": "prisma generate",
    "db:migrate": "prisma migrate dev",
    "db:push": "prisma db push",
    "db:studio": "prisma studio"
  }
}
```

**Команд бүр юу хийдэг вэ:**

```bash
# Prisma Client үүсгэх (schema.prisma өөрчилсний дараа ажиллуулна)
npm run db:generate

# Шинэ migration үүсгэх (schema.prisma өөрчилсний дараа ажиллуулна)
npm run db:migrate

# Migration үүсгэхгүйгээр schema өөрчлөлт оруулах (development үед хурдан)
npm run db:push

# Prisma Studio нээх (browser дээр database харах)
npm run db:studio
```

---

## Prisma Studio - Database-ийн visual editor

Prisma Studio бол таны database-ийн Excel шиг зүйл. Ингэж ажиллуулна:

```bash
npx prisma studio
```

Энэ нь browser дээр хуудас нээнэ, үүн дээр:
- Өгөгдлөө table хэлбэрээр харна
- Бичлэг нэмэх, засах, устгах
- Код бичихгүйгээр database турших

**Юунд тохиромжтой:**
- Өгөгдөл зөв эсэхийг шалгах
- Хурдан test өгөгдөл оруулах
- Алдаа засах

---

## Түгээмэл алдаа болон засвар

### Алдаа: "Environment variable not found"
**Засвар:** `.env` файл дотор `DATABASE_URL` байгаа эсэх, зөв форматтай эсэхийг шалгана.

### Алдаа: "P2002: Unique constraint failed"
**Засвар:** Аль хэдийн байгаа бичлэг үүсгэх гэж байна. Жишээ нь database дээр аль хэдийн байгаа email-тэй хэрэглэгч үүсгэх гэж байна.

### Алдаа: "Cannot find module '@prisma/client'"
**Засвар:** `npm install @prisma/client` болон `npx prisma generate` ажиллуулна

### Алдаа: "The table 'User' does not exist"
**Засвар:** `npx prisma migrate dev` эсвэл `npx prisma db push` ажиллуулж table-уудыг үүсгэнэ.

---

## Бодит туршлагаас олсон зөвлөмж

### 1. ID generation - тусдаа package суулгах шаардлагагүй

Prisma-д ID generate хийх function-ууд аль хэдийн суусан байдаг. Тусдаа nanoid, uuid, cuid package суулгах хэрэггүй:

```prisma
model User {
  // Эдгээр бүгд ажиллана, тусдаа суулгах шаардлагагүй:
  id String @id @default(cuid())    // CUID (Collision Resistant Unique ID)
  // эсвэл
  id String @id @default(uuid())    // UUID v4
  // эсвэл
  id String @id @default(nanoid())  // NanoID (богино, URL-friendly)
}
```

**Анхаар:** Эдгээр function-ууд Prisma-д built-in байдаг. npm install хийх шаардлагагүй!

### 2. Төвөгтэй query-д raw SQL ашиглах (тусдаа library хэрэггүй)

Маш төвөгтэй query бичих шаардлагатай үед postgres гэх мэт тусдаа library суулгахын оронд Prisma-ын өөрийнх нь raw SQL ашиглах илүү хялбар:

```typescript
// Энгийн raw SQL query
const users = await prisma.$queryRaw`
  SELECT * FROM "User"
  WHERE email LIKE ${`%${searchTerm}%`}
`;

// SQL файлаас уншиж ашиглах (төвөгтэй query-д тохиромжтой)
import { readFileSync } from 'fs';
import { join } from 'path';

const sqlQuery = readFileSync(
  join(process.cwd(), 'sql', 'monthly-report.sql'),
  'utf-8'
);

// SQL файлын агуулгыг шууд ашиглах
const results = await prisma.$queryRawUnsafe(sqlQuery);

// Parameter-тэй ашиглах
const results = await prisma.$queryRaw`
  SELECT
    u.name,
    COUNT(p.id) as post_count,
    AVG(p.views) as avg_views
  FROM "User" u
  LEFT JOIN "Post" p ON u.id = p."authorId"
  WHERE p.created_at >= ${startDate}
  GROUP BY u.id, u.name
  HAVING COUNT(p.id) > 5
  ORDER BY avg_views DESC
`;
```

**Хэрхэн ашиглах:**
```typescript
// API route дээр
import { prisma } from '@/lib/db';

export async function GET() {
  // Энгийн query-д Prisma-ын method ашиглах
  const user = await prisma.user.findUnique({ where: { id } });

  // Төвөгтэй query-д raw SQL ашиглах
  const report = await prisma.$queryRaw`
    SELECT * FROM "User"
    WHERE created_at > ${yesterday}
  `;

  return NextResponse.json({ user, report });
}
```

**Ашиг тус:**
- Тусдаа library суулгах шаардлагагүй
- SQL файл ашиглахад хялбар
- Database админ SQL шууд бичиж өгч болно
- Prisma connection ашигладаг тул тусдаа тохиргоо хэрэггүй
- Type safety-н дэмжлэг байдаг

### 3. Vercel deployment дээр алдаа гарахаас сэргийлэх

**Асуудал:** Vercel дээр deploy хийхэд Prisma Client generated файл байхгүй бол build fail хийнэ.

**Шийдэл:** `package.json` дээр `postinstall` script нэм:

```json
{
  "scripts": {
    "postinstall": "prisma generate",
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  }
}
```

**Юу болдог вэ:**
- `npm install` ажиллах бүрт `prisma generate` автоматаар ажиллана
- Vercel build үед Prisma Client үүсч, deployment амжилттай болно
- Local development дээр ч давтан `prisma generate` хийх шаардлагагүй

**Анхаар:** Энэ нь production deployment-д заавал хэрэгтэй!

### 4. Connection тоог хянах

Production дээр хэт олон database холболт үүсгэхгүй байх нь чухал:

```typescript
// lib/db.ts
import { PrismaClient } from '@prisma/client';

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined;
};

export const prisma = globalForPrisma.prisma ?? new PrismaClient({
  log: process.env.NODE_ENV === 'development'
    ? ['query', 'error', 'warn']
    : ['error'],
});

// Development үед global-д хадгалж олон холболт үүсгэхээс сэргийлнэ
if (process.env.NODE_ENV !== 'production') {
  globalForPrisma.prisma = prisma;
}
```

**Яагаад чухал вэ:**
- Neon-д холболтын лимит байдаг
- Хэт олон холболт үүсгэвэл алдаа гарна
- Энэ pattern нь нэг instance ашиглуулна

---

## Анхан шатны зөвлөмж

1. **Үргэлж try-catch ашигла**: Database үйлдэл амжилтгүй болж болно. try-catch блок ашигла.

2. **Prisma Studio ашигла**: Өгөгдлөө visual-аар харах нь code-оос харахаас илүү ойлгомжтой.

3. **Энгийн зүйлээс эхэл**: Үндсэн үйлдлүүдээс (create, read) эхэл, дараа нь ахисан зүйл хий.

4. **Алдааны мессеж уншаарай**: Prisma маш сайн алдааны мессеж өгдөг. Сайн уншаарай!

5. **Prisma docs шалга**: https://www.prisma.io/docs - Маш сайн жишээнүүд байдаг.

6. **TypeScript ашигла**: Prisma-г TypeScript-тэй ашиглахад auto-complete болон алдаа шалгалт сайн ажилладаг.

---

## Дараагийн алхамууд

Одоо үндсийг ойлгосон болохоор:

1. **Өөрийн model үүсгэж үз**: Comment эсвэл Category model нэм
2. **Илүү field нэм**: User дээр avatar, bio гэх мэт field нэм
3. **Relation-тай туршаж үз**: One-to-many, many-to-many харилцаа туршаж үз
4. **Жинхэнэ app хий**: Блог, хийх зүйлийн жагсаалт эсвэл юу ч хийж болно!

---

## Дүгнэлт

Та одоо эдгээрийг мэдэж авлаа:
- Prisma-г Neon PostgreSQL-тэй тохируулах
- Database table (model) тодорхойлох
- Database-тай ажиллах API route үүсгэх
- Түгээмэл database үйлдлүүд хийх (CRUD)
- Pagination, хайлт зэрэг дэвшилтэт функц ашиглах

Prisma database-тай ажиллахыг хялбар, хөгжилтэй болгодог. Үргэлжлүүлэн дадлага хий, бүтээ!

**Хэрэгтэй холбоосууд:**
- Prisma Docs: https://www.prisma.io/docs
- Neon Docs: https://neon.tech/docs
- Next.js API Routes: https://nextjs.org/docs/app/building-your-application/routing/route-handlers
