# Implementing RBAC in Next.js Serverless API Routes

Role-Based Access Control (RBAC) in a "Serverless Backend" (Next.js API routes) works exactly the same conceptually as in a dedicated backend, but relies heavily on stateless tokens (JWT) and middleware instead of server memory.

Since Serverless functions "forget" who is logged in between clicks, we must pass the user's role securely with every single request.

---

## 1. The Strategy: JWTs + Next.js Middleware

The most secure approach for Next.js is using **NextAuth.js** (or writing custom stateless JWT logic) combined with the **Next.js Middleware** file (`middleware.ts`).

### How it operates:
1. **Login:** A teacher logs in. The API route verifies the password in MongoDB.
2. **Token Creation:** The API creates an encrypted JWT containing `{ userId: "123", role: "teacher" }`.
3. **Storage:** This JWT is stored in an HTTP-Only, Secure, SameSite Cookie on the teacher's browser. (HTTP-Only means hackers can't steal it using XSS).
4. **Verification:** On *every* subsequent request, Next.js Middleware intercepts the request, decrypts the cookie, checks the `role`, and either allows or blocks the request.

---

## 2. Example: Defining the Roles

For a school, let's assume three roles:
*   `super_admin` (Principal/IT - Can manage staff, edit website pages, settings)
*   `admin` (Office Staff - Can see admission leads)
*   `teacher` (Can only upload results spreadsheets)

---

## 3. Implementation Steps

### Step 1: The Login Route (Generating the Token)
When a user logs in, you embed their role into the JWT.

```typescript
// app/api/auth/login/route.ts
import { SignJWT } from "jose"; // library for JWT edge compatibility
import { cookies } from "next/headers";

export async function POST(request: Request) {
  const { email, password } = await request.json();
  
  // 1. Check MongoDB for user...
  const user = await db.collection("users").findOne({ email });
  // Verify password here...

  // 2. Create the JWT Payload payload WITH THEIR ROLE
  const payload = {
    userId: user._id.toString(),
    role: user.role // e.g., "teacher"
  };

  // 3. Sign and encrypt the token
  const secret = new TextEncoder().encode(process.env.JWT_SECRET);
  const token = await new SignJWT(payload)
    .setProtectedHeader({ alg: "HS256" })
    .setExpirationTime("8h") // Expire in 8 hours
    .sign(secret);

  // 4. Set the HTTP-Only cookie securely
  cookies().set("authToken", token, {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "strict",
    path: "/"
  });

  return Response.json({ success: true, role: user.role });
}
```

### Step 2: Global Protection (Next.js Middleware)
You create a `middleware.ts` file in the root of your project. This runs *before* any API route or page loads. This is the **Gatekeeper**.

```typescript
// middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';
import { jwtVerify } from 'jose';

// Define which roles can access which API paths
const RBAC_RULES = {
  "/api/results-upload": ["teacher", "super_admin"],
  "/api/leads": ["admin", "super_admin"],
  "/api/settings": ["super_admin"]
};

export async function middleware(request: NextRequest) {
  const path = request.nextUrl.pathname;

  // 1. Only run this check on protected API routes
  if (path.startsWith('/api/') && !path.startsWith('/api/auth')) {
    
    // 2. Extract Token
    const token = request.cookies.get('authToken')?.value;
    
    if (!token) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });

    try {
      // 3. Decrypt token to securely get the role
      const secret = new TextEncoder().encode(process.env.JWT_SECRET);
      const { payload } = await jwtVerify(token, secret);
      const userRole = payload.role as string;

      // 4. Check RBAC Rules based on path
      for (const [route, allowedRoles] of Object.entries(RBAC_RULES)) {
        if (path.startsWith(route) && !allowedRoles.includes(userRole)) {
            // Role found, but not allowed for this route!
            return NextResponse.json({ error: 'Forbidden: Invalid Role' }, { status: 403 });
        }
      }

      // If we made it here, they have permission!
      // Add the user ID to headers so the API route can use it without decrypting again
      const requestHeaders = new Headers(request.headers);
      requestHeaders.set('x-user-id', payload.userId as string);
      requestHeaders.set('x-user-role', userRole);

      return NextResponse.next({
        request: { headers: requestHeaders },
      });

    } catch (error) {
       // Token tampered with, expired, or invalid
      return NextResponse.json({ error: 'Invalid Token' }, { status: 401 });
    }
  }
}

// Ensure middleware only fires on specific paths for performance
export const config = {
  matcher: ['/api/:path*', '/admin/:path*'],
};
```

### Step 3: Inside the API Route (Extra Safety Check)
Inside the actual route handling the logical work, you can extract the headers the middleware injected to verify exactly *who* triggered the action.

```typescript
// app/api/results-upload/route.ts
import { NextResponse } from "next/server";

export async function POST(request: Request) {
  // Middleware already verified they are a teacher/super_admin
  // But we can extract their specific ID if we need to log *which* teacher did it
  
  const userId = request.headers.get("x-user-id");
  const role = request.headers.get("x-user-role");

  // Perform the spreadsheet to PDF logic here...
  // Log action: "Teacher {userId} uploaded Class 10 results"
  
  return NextResponse.json({ success: true, processedBy: userId });
}
```

---

## Summary
There is no difference in security between a dedicated backend and Next.js for RBAC. The "Serverless" rule just forces you to use **Stateless JWTs** and **Middleware** correctly, which is the exact same industry standard you would use in a modern FastAPI/Node architecture anyway.
