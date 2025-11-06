# ARLook - AI-Powered Apartment Inspector

An AI-powered apartment inspection platform that helps international students make informed rental decisions by analyzing apartment tour videos.

## Features

- 🎥 **Video Upload**: Upload apartment tour videos (MP4, MOV, AVI, MKV, WEBM)
- 🤖 **AI Analysis**: GPT-4V analyzes apartment layout, facilities, issues, and safety
- 📊 **Detailed Reports**: Get structured reports with ratings and recommendations
- 📱 **Responsive Design**: Works on desktop and mobile devices
- ⚡ **Real-time Processing**: Fast analysis with loading indicators
- 👤 **User Authentication**: Secure login/registration for ARLookers
- 📋 **Appointment Management**: ARLookers can view and claim available appointments
- 🏠 **Three User Roles**: Customers, ARLookers, and Admins with distinct workflows

## Quick Start

### 🚀 自动安装 (推荐)

**Windows 用户:**
```bash
# 双击运行 install.bat 文件
install.bat
```

**Mac/Linux 用户:**
```bash
# 运行安装脚本
chmod +x install.sh
./install.sh
```

### 📋 手动安装

#### 1. 克隆项目
```bash
git clone https://github.com/LuLu1016/ARLook_AIPMT.git
cd ARLook_AIPMT
```

#### 2. 安装依赖
```bash
npm install
```

#### 3. 配置环境变量
创建 `.env` 文件：
```bash
# 创建环境变量文件
echo "OPENAI_API_KEY=your_openai_api_key_here" > .env
echo "NODE_ENV=development" >> .env
echo "PORT=3000" >> .env
```

**获取 OpenAI API Key:**
1. 访问 [OpenAI Platform](https://platform.openai.com/)
2. 注册或登录
3. 进入 API Keys 部分
4. 创建新的 API Key
5. 复制密钥并粘贴到 `.env` 文件中

#### 4. 启动服务器
```bash
npm start
```

服务器将在 `http://localhost:3000` 启动

#### 5. 使用应用
1. 打开浏览器访问 `http://localhost:3000`
2. 选择您的角色：
   - **👤 客户** - 预约看房，查看检查报告
   - **📹 ARLooker** - 登录后查看并选择可用的预约，上传视频进行分析
   - **👨‍💼 管理员** - 管理预约和任务分配 (密码: `admin2024`)

### 🔐 ARLooker 登录信息

**默认 ARLooker 账户（可用于测试）:**
- Username: `lily_huang` / Email: `lily@upenn.edu` / Password: `arlooker123`
- Username: `grace_li` / Email: `grace@upenn.edu` / Password: `arlooker123`
- Username: `mike_chen` / Email: `mike@upenn.edu` / Password: `arlooker123`
- Username: `sarah_wang` / Email: `sarah@upenn.edu` / Password: `arlooker123`

**新 ARLooker 可以注册账户:**
1. 点击 "I'm an ARLooker" 按钮
2. 点击 "Register here" 创建新账户
3. 填写信息并设置密码（至少6个字符）

## API Endpoints

### Public Endpoints
- `GET /` - Main application page
- `GET /api/health` - Health check endpoint
- `GET /api/appointments` - Get all appointments
- `GET /api/appointments/unassigned` - Get unassigned appointments (for ARLookers)
- `POST /api/appointments` - Create new appointment (customers)

### Authentication
- `POST /api/arlooker/register` - Register new ARLooker account
- `POST /api/arlooker/login` - Login ARLooker

### Protected Endpoints (Requires Authentication)
- `POST /api/appointments/:id/claim` - ARLooker claims an appointment
- `POST /api/analyze` - Upload video for AI analysis

### Admin Endpoints
- `GET /api/arlookers` - Get all ARLooker profiles
- `PUT /api/appointments/:id` - Update appointment (admin assignment)

## How It Works

### Customer Workflow
1. **Schedule Appointment**: Customer fills out appointment form with apartment details
2. **Receive Confirmation**: Customer gets confirmation with appointment ID
3. **View Reports**: Customer can login to check appointment status and view reports

### ARLooker Workflow
1. **Login**: ARLooker logs in with username/password
2. **View Available Appointments**: Dashboard shows all unassigned appointments
3. **Claim Appointment**: ARLooker can claim any available appointment
4. **Upload Video**: Upload apartment tour video for AI analysis
5. **Complete Report**: AI generates detailed inspection report

### Admin Workflow
1. **Login**: Admin logs in with password (`admin2024`)
2. **View All Appointments**: See all scheduled appointments
3. **Assign Tasks**: Assign appointments to ARLookers (optional - ARLookers can also claim)
4. **Monitor Status**: Track appointment completion status

### AI Analysis Process
1. **Video Upload**: ARLooker uploads apartment tour video
2. **Frame Extraction**: System extracts 3 key frames from the video
3. **AI Analysis**: GPT-4V analyzes frames for:
   - Layout and space utilization
   - Visible facilities and appliances
   - Damages, stains, or maintenance issues
   - Safety concerns
   - Overall condition rating (1-5)
4. **Report Generation**: Returns structured JSON report with recommendations

## Mock Mode

If no OpenAI API key is configured, the system will return mock responses for testing purposes. The health check endpoint will show `"openai_configured": false` in this case.

## File Requirements

- **Supported formats**: MP4, MOV, AVI, MKV, WEBM
- **Maximum size**: 100MB
- **Recommended**: Clear, well-lit apartment tour videos

## Development

```bash
# Install development dependencies
npm install

# Start with auto-reload
npm run dev

# Start production server
npm start
```

## Project Structure

```
ARLook_AIPMT/
├── server.js                    # Express server with AI integration
├── package.json                 # Dependencies and scripts
├── .env                         # Environment variables (create this)
├── install.sh                   # Mac/Linux 安装脚本
├── install.bat                  # Windows 安装脚本
├── LOCAL_SETUP_GUIDE.md         # 详细本地部署指南
├── public/                      # Frontend files
│   ├── index.html              # 主页 - 角色选择
│   ├── customer/               # 客户页面
│   │   ├── schedule.html       # 预约表单
│   │   ├── confirmation.html  # 确认页面
│   │   ├── login.html         # 客户登录
│   │   └── dashboard.html     # 客户仪表板
│   ├── admin/                  # 管理员页面
│   │   ├── admin.html         # 管理员仪表板
│   │   ├── admin.js           # 管理员逻辑
│   │   └── admin.css          # 管理员样式
│   └── arlooker/              # ARLooker 页面
│       ├── login.html         # ARLooker 登录页面
│       ├── register.html      # ARLooker 注册页面
│       ├── dashboard.html     # ARLooker 仪表板
│       ├── dashboard.js       # ARLooker 逻辑
│       └── upload.html        # 视频上传页面
├── data/                       # 数据存储
│   ├── appointments.json      # 预约数据
│   └── arlookers.json         # ARLooker 账户数据（自动创建）
├── uploads/                    # 上传文件存储
└── test_videos/               # 测试视频
```

## Technologies Used

- **Backend**: Node.js, Express.js
- **AI**: OpenAI GPT-4V (Vision)
- **File Processing**: Multer, FFmpeg
- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Styling**: Pure CSS (no frameworks)

## Troubleshooting

### Server won't start
- Make sure all dependencies are installed: `npm install`
- Check if port 3000 is available
- Verify your `.env` file exists and has the correct format

### OpenAI API errors
- Verify your API key is correct in the `.env` file
- Check your OpenAI account has sufficient credits
- Ensure the API key has access to GPT-4V

### Video processing issues
- Make sure FFmpeg is installed on your system
- Check video file format is supported
- Verify file size is under 100MB

## License

MIT License - see LICENSE file for details

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

---

**Note**: This is an MVP (Minimum Viable Product) designed for demonstration purposes. For production use, consider adding user authentication, database storage, and enhanced security measures.
