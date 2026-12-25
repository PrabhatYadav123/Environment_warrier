# Environment Warrior CMS

A full-stack MERN CMS for an environmental group. It has public pages for visitors and a protected admin panel for creating, editing, drafting, publishing and deleting rich media blog posts.

## Features

- React public site with home, about, blogs, single blog, gallery, videos and contact pages
- Admin login with JWT
- Blank admin login form with no exposed default credentials
- Multiple admin/author account management from the CMS
- Admin dashboard with blog, draft, like and view analytics
- Blog CRUD with draft/published status
- Edit existing uploaded media, including removing gallery items and replacing featured image, video or audio
- Built-in rich text editor controls
- Category management
- Search, category filtering and pagination
- Image, video and audio uploads
- Local development uploads by default
- Cloudinary-ready uploads when credentials are added
- Portable media URLs so uploaded images render correctly in local and deployed environments
- 

## Tech Stack

- Frontend: React, Vite, React Router, Tailwind CSS, Axios
- Backend: Node.js, Express, MongoDB, Mongoose, JWT, Multer
- Media: local uploads for testing, Cloudinary for production

## Local Setup

1. Install dependencies:

```bash
npm install
```

2. Create environment files:

```bash
cp server/.env.example server/.env
cp client/.env.example client/.env
```

3. Start MongoDB locally, or replace `MONGO_URI` in `server/.env` with your MongoDB Atlas connection string.

4. Create the first admin account explicitly:

```bash
npm run create-admin -- --name="Your Name" --email="you@example.com" --password="use-a-strong-password"
```

5. Seed starter categories and demo content:

```bash
npm run seed
```

6. Run both frontend and backend:

```bash
npm run dev
```

Open:

- Frontend: `http://localhost:5173`
- API: `http://localhost:5000/api/health`
- Admin: `http://localhost:5173/admin`

After logging in as an admin, open `Admin > Users` to create more admin or author accounts.

## Cloudinary

For local testing, uploads are saved in `server/uploads` and served from the backend. For hosted production, add these values to `server/.env`:

```bash
CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret
SERVER_PUBLIC_URL=https://your-backend-url.com
```

When Cloudinary credentials are present, the server uses Cloudinary automatically.

Local uploads are stored in MongoDB as `/uploads/...` paths and expanded to the current API origin when blogs are returned. Cloudinary media keeps its secure Cloudinary URL.

## Firebase Hosting Note

Firebase Hosting can host the React frontend after `npm run build`. The Express API still needs a Node host such as Render, Railway or Firebase Functions. If you want Firebase-only hosting later, move the Express routes into Firebase Functions and set `VITE_API_URL` to the deployed function URL.

## Production Hosting Checklist

1. Create a MongoDB Atlas database and set `MONGO_URI` on the backend host.
2. Create a Cloudinary account and set `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY` and `CLOUDINARY_API_SECRET`.
3. Deploy the Express backend to Render, Railway or Firebase Functions.
4. Set backend environment variables:

```env
NODE_ENV=production
PORT=5000
MONGO_URI=your-atlas-uri
JWT_SECRET=use-a-long-random-secret
CLIENT_URL=https://your-firebase-site.web.app
SERVER_PUBLIC_URL=https://your-backend-url.com
CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret
```

5. Create the first admin on the production backend:

```bash
npm run create-admin -- --name="Your Name" --email="you@example.com" --password="use-a-strong-password"
```

6. Set the frontend production API URL:

```env
VITE_API_URL=https://your-backend-url.com/api
```

7. Build and deploy the frontend to Firebase Hosting:

```bash
npm run build
firebase deploy
```


const userSchema=new mongoose.Schema({
    name:String,
    email:String,
    password:String
})

const User= mongoose.model("User",userSchema);

export default User;

In route

app.post("/api/users",userController);

const userController=async(req,res)=>{
    try {
  const {email}=req.body
    const isEmailExits=await User.findOne({email});
    if(isEmailExits){
        res.status(409).json({message:"Email already exists})
    }
    const user=await User.create(req.body);

    res.status(201).json({
        success:true,
        data:user
    })
    }
    catch (err){
        return res.status(500).json({
            success:false,
            message:err.message
        })
    }
  
}

// POST /api/login

Requirements:

Get email and password from req.body.
Find the user by email.
If user doesn't exist → 401.
Compare the incoming password with the stored password using bcrypt.
If password doesn't match → 401.
If correct → generate a JWT.
Return the token in the response.

Don't worry about making it production-perfect.

Write the schema/model assumptions + route + controller. I'll review it like an interviewer.

Schema

app.post("/api/login", loginController)

const loginController=async(req,res)=>{
    try{

const {email,password}=req.body;
const user=await User.findOne({email});
const isValidPasswor=await bycrypt.compare(password,user.password)
if(!user || !isValidPasswor){
   return res.status(401).json({
        message:"Invalid Credential"
    })
}

const token=jwt.sign({
    userId:user._id,
    role:user.role
},
process.env.JWT_SECRET,
{expiresIn:"1d"}
)

res.json({
success:true,
email:req.email,
name:req.name:
token
})
}catch (err){
  return  res.status(500).json({
        success:false,
        message:err.message
    })
}

}



Implementation 2 — Protected API 🔥

Now we'll use the JWT you just generated.

Create:

GET /api/profile

Requirements:

React sends:

Authorization: Bearer <token>
Middleware extracts the token.
Verify token using jwt.verify().
Put decoded information into req.user.
Call next().
Controller returns the logged-in user's information.

Write the middleware + route + controller yourself.

This one is very important because it connects JWT → middleware → req.user → controller, which is something you've already encountered in your project


const userSchema=new mongoose.Schema({
    name:{type:String,trim:true,required:true},
    email:{type:String,trim:true,required:true,unique:true}
    password:{type:String,required:true,minlength:8}
})

const User=mongoose.model("User",userSchema);

export default User;

const app = express();

app.get("/api/profile",authMiddleWare,profileController)


const authMiddleWare=async(req,res,next)=>{
const token=req.headers.authorization;
if(!token){
    res.status(401);
    throw new Error("Invalid Token)
}

const decoded=jwt.verify(token,process.env.JWT_SECRET);
req.user=await User.findById({decoded.id});

if(!req.user){
    res.status(403);
    throw new Error("User is not authorized)
}
next();
}

const profileController=async(req,res)=>{
    const {email}=req.email
    const user=await User.findOne({email});

    res.json({
        data:user
    })

}
## RAG blog assistant

The public site includes an “Ask our blogs” chat panel. It retrieves relevant passages from published blogs and answers from those passages, with links back to the matching articles.

### Configuration

Set `GEMINI_API_KEY` in `server/.env` and in the server deployment environment. Optional model overrides are `GEMINI_EMBEDDING_MODEL` (defaults to `gemini-embedding-001`) and `GEMINI_CHAT_MODEL` (defaults to `gemini-2.5-flash`).

Published blog content, including its topic/category and tags, is split into overlapping chunks, embedded with Gemini, and stored with the numeric vectors in MongoDB's `blogchunks` collection. New and edited published blogs are indexed when saved. Retrieval embeds each question, compares it with stored vectors using cosine similarity, and gives the best passages to Gemini to draft an answer.

### Index existing blogs

Log in as an admin, then call the protected indexing endpoint with the token from the admin login:

```sh
curl -X POST "$API_URL/api/chat/index" \
  -H "Authorization: Bearer $TOKEN"
```

The response reports the number indexed and any blog failures. Check progress or index state with `GET /api/chat/index` using the same authorization header. Re-running the POST resumes blogs that are still missing from the index.

The public chat endpoint is `POST /api/chat` with JSON `{ "question": "How can communities reduce plastic waste?" }`. It returns an answer and related published blog slugs. Requests are rate limited.

