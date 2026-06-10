<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
    <title>IFRI Inventory - نظام إدارة المخزن والمبيعات</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Cairo', 'Segoe UI', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            direction: rtl;
        }
        
        /* شاشة تسجيل الدخول */
        .login-screen {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 10000;
            transition: all 0.5s ease;
        }
        
        .login-screen.hidden {
            display: none;
        }
        
        .login-card {
            background: white;
            border-radius: 32px;
            padding: 40px 30px;
            width: 90%;
            max-width: 380px;
            text-align: center;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
        }
        
        .login-logo {
            font-size: 48px;
            font-weight: 900;
            color: #667eea;
            margin-bottom: 10px;
        }
        
        .login-input {
            width: 100%;
            padding: 14px;
            border: 2px solid #e2e8f0;
            border-radius: 16px;
            font-size: 18px;
            text-align: center;
            margin: 20px 0;
            font-family: monospace;
            letter-spacing: 4px;
        }
        
        .login-btn {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            border: none;
            padding: 14px;
            border-radius: 16px;
            font-size: 16px;
            font-weight: bold;
            width: 100%;
            cursor: pointer;
        }
        
        /* واجهة التطبيق الرئيسية */
        .app-container {
            display: none;
        }
        
        .app-container.visible {
            display: block;
        }
        
        /* شريط التنقل العلوي */
        .top-bar {
            background: white;
            padding: 12px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        .logo-small {
            font-size: 20px;
            font-weight: 800;
            background: linear-gradient(135deg, #667eea, #764ba2);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .user-info {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .logout-btn {
            background: #f56565;
            color: white;
            border: none;
            padding: 6px 12px;
            border-radius: 20px;
            cursor: pointer;
            font-size: 12px;
        }
        
        /* شريط التنقل السفلي */
        .bottom-nav {
            position: fixed;
            bottom: 0;
            left: 0;
            right: 0;
            background: white;
            display: flex;
            justify-content: space-around;
            padding: 12px 16px;
            box-shadow: 0 -2px 10px rgba(0,0,0,0.1);
            z-index: 100;
        }
        
        .nav-item {
            text-align: center;
            cursor: pointer;
            padding: 8px;
            border-radius: 12px;
            flex: 1;
            transition: all 0.3s;
            color: #a0aec0;
        }
        
        .nav-item.active {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
        }
        
        .nav-item i {
            font-size: 22px;
            display: block;
            margin-bottom: 4px;
        }
        
        .nav-item span {
            font-size: 11px;
        }
        
        /* المحتوى الرئيسي */
        .main-content {
            padding: 20px;
            padding-bottom: 80px;
            max-width: 600px;
            margin: 0 auto;
        }
        
        .page {
            display: none;
            animation: fadeIn 0.3s ease;
        }
        
        .page.active {
            display: block;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        /* البطاقات */
        .card {
            background: white;
            border-radius: 20px;
            padding: 20px;
            margin-bottom: 16px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.08);
        }
        
        .card-title {
            font-size: 18px;
            font-weight: 800;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 8px;
            color: #2d3748;
        }
        
        /* إحصائيات */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 12px;
            margin-bottom: 20px;
        }
        
        .stat-card {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            border-radius: 20px;
            padding: 18px;
            text-align: center;
        }
        
        .stat-value {
            font-size: 28px;
            font-weight: 800;
        }
        
        .stat-label {
            font-size: 12px;
            opacity: 0.9;
            margin-top: 5px;
        }
        
        /* المنتجات */
        .product-item {
            background: #f7fafc;
            border-radius: 16px;
            padding: 15px;
            margin-bottom: 12px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            transition: all 0.2s;
        }
        
        .product-item:hover {
            transform: translateX(-5px);
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }
        
        .product-info h4 {
            font-size: 16px;
            margin-bottom: 5px;
        }
        
        .product-info p {
            font-size: 12px;
            color: #718096;
        }
        
        .product-price {
            font-weight: 800;
            color: #667eea;
            font-size: 16px;
        }
        
        .product-stock {
            font-size: 12px;
            margin-top: 4px;
        }
        
        .stock-low {
            color: #f56565;
        }
        
        .stock-ok {
            color: #48bb78;
        }
        
        /* الأزرار */
        .btn {
            border: none;
            padding: 10px 18px;
            border-radius: 12px;
            font-size: 14px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s;
            font-family: inherit;
        }
        
        .btn-primary {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
        }
        
        .btn-success {
            background: linear-gradient(135deg, #48bb78, #276749);
            color: white;
        }
        
        .btn-danger {
            background: linear-gradient(135deg, #f56565, #c53030);
            color: white;
        }
        
        .btn-sm {
            padding: 6px 12px;
            font-size: 12px;
        }
        
        /* الحقول */
        input, select, textarea {
            width: 100%;
            padding: 12px;
            border: 2px solid #e2e8f0;
            border-radius: 12px;
            font-size: 14px;
            font-family: inherit;
            margin-bottom: 12px;
            transition: all 0.2s;
        }
        
        input:focus, select:focus, textarea:focus {
            outline: none;
            border-color: #667eea;
            box-shadow: 0 0 0 3px rgba(102,126,234,0.1);
        }
        
        /* نافذة منبثقة */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0,0,0,0.5);
            align-items: center;
            justify-content: center;
            z-index: 1000;
        }
        
        .modal.show {
            display: flex;
        }
        
        .modal-content {
            background: white;
            border-radius: 24px;
            padding: 24px;
            width: 90%;
            max-width: 500px;
            max-height: 85vh;
            overflow-y: auto;
        }
        
        /* تنبيهات */
        .alert {
            padding: 12px;
            border-radius: 12px;
            margin-bottom: 10px;
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 13px;
        }
        
        .alert-warning {
            background: #fff5f5;
            border-right: 3px solid #f56565;
            color: #c53030;
        }
        
        .alert-success {
            background: #f0fff4;
            border-right: 3px solid #48bb78;
            color: #276749;
        }
        
        /* السلة */
        .cart-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 12px 0;
            border-bottom: 1px solid #e2e8f0;
        }
        
        .cart-total {
            margin-top: 15px;
            padding-top: 15px;
            border-top: 2px solid #e2e8f0;
            font-size: 18px;
            font-weight: 800;
            text-align: left;
        }
        
        /* البحث */
        .search-box {
            width: 100%;
            padding: 12px;
            border: 2px solid #e2e8f0;
            border-radius: 30px;
            margin-bottom: 15px;
            padding-right: 40px;
            background: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="%23999" stroke-width="2"><circle cx="10" cy="10" r="7"/><line x1="21" y1="21" x2="15" y2="15"/></svg>') no-repeat right 12px center;
        }
        
        /* شريط التقدم */
        .progress-bar {
            height: 6px;
            background: #e2e8f0;
            border-radius: 3px;
            overflow: hidden;
            margin: 8px 0;
        }
        
        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #48bb78, #38a169);
            border-radius: 3px;
            transition: width 0.3s;
        }
        
        @media (max-width: 500px) {
            .main-content { padding: 12px; }
            .stats-grid { gap: 8px; }
            .stat-value { font-size: 22px; }
        }
    </style>
</head>
<body>

<!-- شاشة تسجيل الدخول -->
<div class="login-screen" id="loginScreen">
    <div class="login-card">
        <div class="login-logo">📦 IFRI</div>
        <div style="color: #718096; margin-bottom: 20px;">نظام إدارة المخزن والمبيعات</div>
        <input type="password" class="login-input" id="loginPassword" placeholder="••••" maxlength="4" onkeypress="if(event.key==='Enter') checkLogin()">
        <button class="login-btn" onclick="checkLogin()">
            <i class="fas fa-sign-in-alt"></i> دخول
        </button>
        <div style="margin-top: 15px; font-size: 12px; color: #a0aec0;">
            الكود الافتراضي: <strong>1234</strong>
        </div>
    </div>
</div>

<!-- التطبيق الرئيسي -->
<div class="app-container" id="appContainer">

    <!-- الشريط العلوي -->
    <div class="top-bar">
        <div class="logo-small">
            <i class="fas fa-boxes"></i> IFRI
        </div>
        <div class="user-info">
            <span style="font-size: 12px;" id="userName">مدير المخزن</span>
            <button class="logout-btn" onclick="logout()">
                <i class="fas fa-sign-out-alt"></i>
            </button>
        </div>
    </div>

    <!-- المحتوى الرئيسي -->
    <div class="main-content">
        
        <!-- الصفحة الرئيسية -->
        <div id="homePage" class="page active">
            
            <!-- الإحصائيات -->
            <div class="stats-grid">
                <div class="stat-card">
                    <div class="stat-value" id="statProducts">0</div>
                    <div class="stat-label">📦 إجمالي المنتجات</div>
                </div>
                <div class="stat-card">
                    <div class="stat-value" id="statValue">0</div>
                    <div class="stat-label">💰 قيمة المخزون (دج)</div>
                </div>
                <div class="stat-card">
                    <div class="stat-value" id="statLowStock">0</div>
                    <div class="stat-label">⚠️ منتجات منخفضة</div>
                </div>
                <div class="stat-card">
                    <div class="stat-value" id="statTodaySales">0</div>
                    <div class="stat-label">🛒 مبيعات اليوم</div>
                </div>
            </div>
            
            <!-- تنبيهات المخزون -->
            <div class="card">
                <div class="card-title">
                    <i class="fas fa-bell"></i> التنبيهات
                </div>
                <div id="alertsList"></div>
            </div>
            
            <!-- آخر المبيعات -->
            <div class="card">
                <div class="card-title">
                    <i class="fas fa-history"></i> آخر المبيعات
                </div>
                <div id="recentSales"></div>
            </div>
        </div>
        
        <!-- صفحة المنتجات -->
        <div id="productsPage" class="page">
            <div class="card">
                <div class="card-title">
                    <i class="fas fa-boxes"></i> قائمة المنتجات
                    <button class="btn btn-primary btn-sm" onclick="showAddProductModal()" style="margin-right: auto;">
                        <i class="fas fa-plus"></i> جديد
                    </button>
                </div>
                <input type="text" class="search-box" id="productSearch" placeholder="بحث عن منتج..." onkeyup="renderProducts()">
                <div id="productsList"></div>
            </div>
        </div>
        
        <!-- صفحة نقطة البيع -->
        <div id="posPage" class="page">
            <div class="card">
                <div class="card-title">
                    <i class="fas fa-shopping-cart"></i> نقطة البيع
                </div>
                <input type="text" class="search-box" id="posSearch" placeholder="بحث عن منتج..." onkeyup="renderPOS()">
                <div id="posProductsList"></div>
            </div>
            
            <!-- السلة -->
            <div class="card" style="position: sticky; bottom: 70px; background: white; margin-bottom: 0;">
                <div style="display: flex; justify-content: space-between; align-items: center;">
                    <div>
                        <i class="fas fa-shopping-basket"></i>
                        <strong>السلة</strong>
                        (<span id="cartCount">0</span>)
                    </div>
                    <div>
                        <strong id="cartTotal">0</strong> دج
                    </div>
                    <button class="btn btn-success btn-sm" onclick="showCartModal()">
                        <i class="fas fa-eye"></i> عرض
                    </button>
                </div>
            </div>
        </div>
        
        <!-- صفحة الديون -->
        <div id="debtsPage" class="page">
            <div class="card">
                <div class="card-title">
                    <i class="fas fa-hand-holding-usd"></i> الديون
                    <button class="btn btn-primary btn-sm" onclick="showAddDebtModal()" style="margin-right: auto;">
                        <i class="fas fa-plus"></i> دين جديد
                    </button>
                </div>
                
                <!-- ملخص الديون -->
                <div style="background: #f56565; color: white; padding: 15px; border-radius: 16px; margin-bottom: 15px;">
                    <div style="font-size: 12px;">إجمالي الديون المستحقة</div>
                    <div style="font-size: 28px; font-weight: 800;" id="totalDebts">0</div>
                </div>
                
                <div id="debtsList"></div>
            </div>
        </div>
        
        <!-- صفحة التقارير -->
        <div id="reportsPage" class="page">
            <div class="card">
                <div class="card-title">
                    <i class="fas fa-chart-line"></i> التقارير والإحصائيات
                </div>
                
                <div style="margin-bottom: 20px;">
                    <label>اختر الفترة:</label>
                    <select id="reportPeriod" onchange="renderReports()">
                        <option value="today">اليوم</option>
                        <option value="week">هذا الأسبوع</option>
                        <option value="month">هذا الشهر</option>
                        <option value="all">كل الوقت</option>
                    </select>
                </div>
                
                <!-- أفضل المنتجات مبيعاً -->
                <h4 style="margin: 15px 0 10px;">🏆 أفضل المنتجات مبيعاً</h4>
                <div id="topProducts"></div>
                
                <!-- مبيعات اليوم -->
                <h4 style="margin: 15px 0 10px;">📊 المبيعات</h4>
                <div id="salesStats"></div>
                
                <!-- أزرار التصدير -->
                <div style="display: flex; gap: 10px; margin-top: 20px;">
                    <button class="btn btn-primary" onclick="exportCSV()">
                        <i class="fas fa-file-excel"></i> تصدير Excel
                    </button>
                    <button class="btn btn-success" onclick="backupData()">
                        <i class="fas fa-download"></i> نسخ احتياطي
                    </button>
                </div>
            </div>
        </div>
        
        <!-- صفحة الإعدادات -->
        <div id="settingsPage" class="page">
            <div class="card">
                <div class="card-title">
                    <i class="fas fa-cog"></i> الإعدادات
                </div>
                
                <h4 style="margin-bottom: 10px;">🔐 تغيير كلمة المرور</h4>
                <input type="password" id="oldPassword" placeholder="الكود الحالي">
                <input type="password" id="newPassword" placeholder="الكود الجديد">
                <input type="password" id="confirmPassword" placeholder="تأكيد الكود الجديد">
                <button class="btn btn-primary" onclick="changePassword()">تغيير الكود</button>
                
                <hr style="margin: 20px 0;">
                
                <h4 style="margin-bottom: 10px;">⚙️ إعدادات المخزون</h4>
                <label>حد التنبيه للمخزون المنخفض:</label>
                <input type="number" id="minStockAlert" min="1" value="10">
                <button class="btn btn-primary" onclick="saveSettings()">حفظ الإعدادات</button>
                
                <hr style="margin: 20px 0;">
                
                <h4 style="margin-bottom: 10px;">💾 إدارة البيانات</h4>
                <button class="btn btn-success" onclick="backupData()" style="width: 100%; margin-bottom: 10px;">
                    <i class="fas fa-download"></i> عمل نسخة احتياطية
                </button>
                <button class="btn btn-info" onclick="restoreData()" style="width: 100%; margin-bottom: 10px;">
                    <i class="fas fa-upload"></i> استعادة بيانات
                </button>
                <button class="btn btn-danger" onclick="resetAllData()" style="width: 100%;">
                    <i class="fas fa-trash"></i> مسح جميع البيانات
                </button>
            </div>
        </div>
    </div>
    
    <!-- الشريط السفلي -->
    <div class="bottom-nav">
        <div class="nav-item active" onclick="switchPage('home')">
            <i class="fas fa-home"></i>
            <span>الرئيسية</span>
        </div>
        <div class="nav-item" onclick="switchPage('products')">
            <i class="fas fa-boxes"></i>
            <span>المنتجات</span>
        </div>
        <div class="nav-item" onclick="switchPage('pos')">
            <i class="fas fa-shopping-cart"></i>
            <span>البيع</span>
        </div>
        <div class="nav-item" onclick="switchPage('debts')">
            <i class="fas fa-hand-holding-usd"></i>
            <span>الديون</span>
        </div>
        <div class="nav-item" onclick="switchPage('reports')">
            <i class="fas fa-chart-line"></i>
            <span>التقارير</span>
        </div>
        <div class="nav-item" onclick="switchPage('settings')">
            <i class="fas fa-cog"></i>
            <span>الإعدادات</span>
        </div>
    </div>
</div>

<!-- نافذة إضافة منتج -->
<div id="addProductModal" class="modal">
    <div class="modal-content">
        <h3 style="margin-bottom: 20px;"><i class="fas fa-plus"></i> إضافة منتج جديد</h3>
        <input type="text" id="productName" placeholder="اسم المنتج *">
        <input type="text" id="productBarcode" placeholder="الباركود (اختياري)">
        <input type="number" id="productPrice" placeholder="السعر (دج) *">
        <input type="number" id="productQuantity" placeholder="الكمية *" value="0">
        <input type="number" id="productMinStock" placeholder="حد التنبيه" value="10">
        <div style="display: flex; gap: 10px;">
            <button class="btn btn-primary" style="flex: 1;" onclick="addProduct()">إضافة</button>
            <button class="btn btn-danger" onclick="closeModal('addProductModal')">إلغاء</button>
        </div>
    </div>
</div>

<!-- نافذة تعديل منتج -->
<div id="editProductModal" class="modal">
    <div class="modal-content">
        <h3 style="margin-bottom: 20px;"><i class="fas fa-edit"></i> تعديل المنتج</h3>
        <input type="hidden" id="editProductId">
        <input type="text" id="editName" placeholder="اسم المنتج">
        <input type="text" id="editBarcode" placeholder="الباركود">
        <input type="number" id="editPrice" placeholder="السعر">
        <input type="number" id="editQuantity" placeholder="الكمية">
        <input type="number" id="editMinStock" placeholder="حد التنبيه">
        <div style="display: flex; gap: 10px;">
            <button class="btn btn-success" style="flex: 1;" onclick="updateProduct()">حفظ</button>
            <button class="btn btn-danger" onclick="closeModal('editProductModal')">إلغاء</button>
        </div>
    </div>
</div>

<!-- نافذة السلة -->
<div id="cartModal" class="modal">
    <div class="modal-content">
        <h3 style="margin-bottom: 20px;"><i class="fas fa-shopping-basket"></i> سلة المشتريات</h3>
        <div id="cartItemsList"></div>
        <div class="cart-total">
            المجموع: <span id="cartModalTotal">0</span> دج
        </div>
        <div style="display: flex; gap: 10px; margin-top: 20px;">
            <input type="text" id="customerName" placeholder="اسم الزبون (اختياري)" style="flex: 1;">
        </div>
        <div style="display: flex; gap: 10px; margin-top: 10px;">
            <button class="btn btn-danger" onclick="clearCart()">إفراغ السلة</button>
            <button class="btn btn-success" style="flex: 1;" onclick="completeSale()">تأكيد البيع</button>
        </div>
    </div>
</div>

<!-- نافذة إضافة دين -->
<div id="addDebtModal" class="modal">
    <div class="modal-content">
        <h3 style="margin-bottom: 20px;"><i class="fas fa-hand-holding-usd"></i> تسجيل دين جديد</h3>
        <input type="text" id="debtClientName" placeholder="اسم الزبون *">
        <input type="tel" id="debtPhone" placeholder="رقم الهاتف (اختياري)">
        <input type="number" id="debtAmount" placeholder="المبلغ (دج) *">
        <input type="date" id="debtDueDate">
        <textarea id="debtNotes" rows="2" placeholder="ملاحظات"></textarea>
        <div style="display: flex; gap: 10px;">
            <button class="btn btn-primary" style="flex: 1;" onclick="addDebt()">تسجيل</button>
            <button class="btn btn-danger" onclick="closeModal('addDebtModal')">إلغاء</button>
        </div>
    </div>
</div>

<!-- نافذة تسديد دين -->
<div id="payDebtModal" class="modal">
    <div class="modal-content">
        <h3 style="margin-bottom: 20px;"><i class="fas fa-money-bill"></i> تسديد دين</h3>
        <input type="hidden" id="payDebtId">
        <div id="debtInfo" style="margin-bottom: 15px; padding: 10px; background: #f7fafc; border-radius: 12px;"></div>
        <input type="number" id="paymentAmount" placeholder="المبلغ المراد تسديده *">
        <div style="display: flex; gap: 10px; margin-top: 20px;">
            <button class="btn btn-success" style="flex: 1;" onclick="recordPayment()">تسديد</button>
            <button class="btn btn-danger" onclick="closeModal('payDebtModal')">إلغاء</button>
        </div>
    </div>
</div>

<script>
    // ========== البيانات العامة ==========
    let products = [];
    let sales = [];
    let debts = [];
    let cart = [];
    let settings = {
        minStockAlert: 10,
        password: '1234' // الكود الافتراضي
    };
    
    let currentEditId = null;
    
    // ========== تحميل البيانات ==========
    function loadData() {
        const savedProducts = localStorage.getItem('ifri_products');
        if (savedProducts) products = JSON.parse(savedProducts);
        else {
            // بيانات تجريبية
            products = [
                { id: 1, name: 'كوكا كولا 1L', barcode: '123456', price: 120, quantity: 50, minStock: 10 },
                { id: 2, name: 'فانتا 1L', barcode: '654321', price: 110, quantity: 30, minStock: 10 },
                { id: 3, name: 'ماء معدني 1.5L', barcode: '789012', price: 50, quantity: 100, minStock: 20 },
                { id: 4, name: 'عصير برتقال 1L', barcode: '345678', price: 90, quantity: 25, minStock: 10 },
                { id: 5, name: 'سبرايت 1L', barcode: '901234', price: 115, quantity: 40, minStock: 10 },
                { id: 6, name: 'ريد بول 250ml', barcode: '567890', price: 250, quantity: 15, minStock: 5 }
            ];
        }
        
        const savedSales = localStorage.getItem('ifri_sales');
        if (savedSales) sales = JSON.parse(savedSales);
        else sales = [];
        
        const savedDebts = localStorage.getItem('ifri_debts');
        if (savedDebts) debts = JSON.parse(savedDebts);
        else debts = [];
        
        const savedSettings = localStorage.getItem('ifri_settings');
        if (savedSettings) settings = { ...settings, ...JSON.parse(savedSettings) };
        
        document.getElementById('minStockAlert').value = settings.minStockAlert;
        
        renderAll();
    }
    
    function saveData() {
        localStorage.setItem('ifri_products', JSON.stringify(products));
        localStorage.setItem('ifri_sales', JSON.stringify(sales));
        localStorage.setItem('ifri_debts', JSON.stringify(debts));
        localStorage.setItem('ifri_settings', JSON.stringify(settings));
    }
    
    // ========== العرض ==========
    function renderAll() {
        renderStats();
        renderProducts();
        renderPOS();
        renderDebts();
        renderAlerts();
        renderRecentSales();
    }
    
    function renderStats() {
        const totalValue = products.reduce((sum, p) => sum + (p.price * p.quantity), 0);
        const lowStock = products.filter(p => p.quantity < (p.minStock || settings.minStockAlert)).length;
        
        // مبيعات اليوم
        const today = new Date().toDateString();
        const todaySales = sales.filter(s => new Date(s.date).toDateString() === today);
        const todayTotal = todaySales.reduce((sum, s) => sum + s.total, 0);
        
        document.getElementById('statProducts').textContent = products.length;
        document.getElementById('statValue').textContent = totalValue.toLocaleString('en');
        document.getElementById('statLowStock').textContent = lowStock;
        document.getElementById('statTodaySales').textContent = todayTotal.toLocaleString('en');
    }
    
    function renderAlerts() {
        const lowProducts = products.filter(p => p.quantity < (p.minStock || settings.minStockAlert));
        
        if (lowProducts.length === 0) {
            document.getElementById('alertsList').innerHTML = '<div class="alert alert-success"><i class="fas fa-check-circle"></i> جميع المنتجات بحالة جيدة</div>';
        } else {
            document.getElementById('alertsList').innerHTML = lowProducts.map(p => `
                <div class="alert alert-warning">
                    <i class="fas fa-exclamation-triangle"></i>
                    <div>${p.name}: الكمية منخفضة (${p.quantity} < ${p.minStock || settings.minStockAlert})</div>
                </div>
            `).join('');
        }
    }
    
    function renderRecentSales() {
        const recent = sales.slice(0, 5);
        if (recent.length === 0) {
            document.getElementById('recentSales').innerHTML = '<div style="text-align: center; color: #a0aec0;">لا توجد مبيعات بعد</div>';
            return;
        }
        
        document.getElementById('recentSales').innerHTML = recent.map(s => `
            <div style="display: flex; justify-content: space-between; padding: 10px 0; border-bottom: 1px solid #e2e8f0;">
                <div>
                    <div style="font-size: 13px; color: #718096;">${new Date(s.date).toLocaleString('ar')}</div>
                    <div>${s.items.length} منتج</div>
                </div>
                <div style="font-weight: 800; color: #667eea;">${s.total.toLocaleString('en')} دج</div>
            </div>
        `).join('');
    }
    
    function renderProducts() {
        const search = document.getElementById('productSearch')?.value.toLowerCase() || '';
        const filtered = products.filter(p => p.name.toLowerCase().includes(search));
        
        document.getElementById('productsList').innerHTML = filtered.map(p => `
            <div class="product-item">
                <div class="product-info">
                    <h4>${p.name}</h4>
                    <p>${p.barcode ? '📷 ' + p.barcode : 'بدون باركود'}</p>
                    <div class="product-stock ${p.quantity < (p.minStock || settings.minStockAlert) ? 'stock-low' : 'stock-ok'}">
                        المخزون: ${p.quantity}
                    </div>
                </div>
                <div style="text-align: left;">
                    <div class="product-price">${p.price.toLocaleString('en')} دج</div>
                    <div style="margin-top: 8px;">
                        <button class="btn btn-primary btn-sm" onclick="editProduct(${p.id})">
                            <i class="fas fa-edit"></i>
                        </button>
                        <button class="btn btn-danger btn-sm" onclick="deleteProduct(${p.id})">
                            <i class="fas fa-trash"></i>
                        </button>
                    </div>
                </div>
            </div>
        `).join('');
    }
    
    function renderPOS() {
        const search = document.getElementById('posSearch')?.value.toLowerCase() || '';
        const filtered = products.filter(p => p.name.toLowerCase().includes(search) && p.quantity > 0);
        
        document.getElementById('posProductsList').innerHTML = filtered.map(p => `
            <div class="product-item">
                <div class="product-info">
                    <h4>${p.name}</h4>
                    <div class="product-stock stock-ok">المتبقي: ${p.quantity}</div>
                </div>
                <div style="text-align: left;">
                    <div class="product-price">${p.price.toLocaleString('en')} دج</div>
                    <div style="display: flex; gap: 5px; margin-top: 8px;">
                        <input type="number" id="posQty_${p.id}" value="1" min="1" max="${p.quantity}" style="width: 60px; padding: 5px; margin: 0;">
                        <button class="btn btn-success btn-sm" onclick="addToCart(${p.id})">
                            <i class="fas fa-cart-plus"></i>
                        </button>
                    </div>
                </div>
            </div>
        `).join('');
        
        updateCartDisplay();
    }
    
    function renderDebts() {
        const totalDebts = debts.reduce((sum, d) => sum + (d.amount - (d.paid || 0)), 0);
        document.getElementById('totalDebts').textContent = totalDebts.toLocaleString('en');
        
        if (debts.length === 0) {
            document.getElementById('debtsList').innerHTML = '<div style="text-align: center; color: #a0aec0; padding: 20px;">لا توجد ديون مسجلة</div>';
            return;
        }
        
        document.getElementById('debtsList').innerHTML = debts.map(debt => {
            const remaining = debt.amount - (debt.paid || 0);
            const paidPercent = ((debt.paid || 0) / debt.amount) * 100;
            const isPaid = remaining <= 0;
            
            return `
                <div style="background: ${isPaid ? '#f0fff4' : '#fff5f5'}; border-radius: 16px; padding: 15px; margin-bottom: 12px; border-right: 3px solid ${isPaid ? '#48bb78' : '#f56565'};">
                    <div style="display: flex; justify-content: space-between; align-items: start;">
                        <div>
                            <div style="font-weight: 800; font-size: 16px;">${debt.clientName}</div>
                            <div style="font-size: 12px; color: #718096; margin-top: 4px;">
                                ${debt.phone ? '📞 ' + debt.phone : ''}
                                ${debt.dueDate ? ' | 📅 ' + new Date(debt.dueDate).toLocaleDateString('ar') : ''}
                            </div>
                        </div>
                        <div style="text-align: left;">
                            <div style="font-size: 20px; font-weight: 800; color: ${isPaid ? '#48bb78' : '#f56565'};">
                                ${remaining.toLocaleString('en')} دج
                            </div>
                            <div style="font-size: 11px;">من أصل ${debt.amount.toLocaleString('en')} دج</div>
                        </div>
                    </div>
                    <div class="progress-bar" style="margin: 12px 0;">
                        <div class="progress-fill" style="width: ${paidPercent}%"></div>
                    </div>
                    <div style="display: flex; gap: 8px;">
                        ${!isPaid ? `<button class="btn btn-success btn-sm" onclick="openPayDebtModal(${debt.id})"><i class="fas fa-money-bill"></i> تسديد</button>` : ''}
                        <button class="btn btn-danger btn-sm" onclick="deleteDebt(${debt.id})"><i class="fas fa-trash"></i> حذف</button>
                    </div>
                    ${debt.notes ? `<div style="font-size: 12px; color: #718096; margin-top: 10px;">📝 ${debt.notes}</div>` : ''}
                </div>
            `;
        }).join('');
    }
    
    // ========== إدارة المنتجات ==========
    function showAddProductModal() {
        document.getElementById('productName').value = '';
        document.getElementById('productBarcode').value = '';
        document.getElementById('productPrice').value = '';
        document.getElementById('productQuantity').value = '0';
        document.getElementById('productMinStock').value = settings.minStockAlert;
        document.getElementById('addProductModal').classList.add('show');
    }
    
    function addProduct() {
        const name = document.getElementById('productName').value.trim();
        const price = parseFloat(document.getElementById('productPrice').value);
        const quantity = parseInt(document.getElementById('productQuantity').value);
        
        if (!name || !price || isNaN(quantity)) {
            alert('يرجى ملء جميع الحقول المطلوبة');
            return;
        }
        
        products.push({
            id: Date.now(),
            name,
            barcode: document.getElementById('productBarcode').value.trim(),
            price,
            quantity,
            minStock: parseInt(document.getElementById('productMinStock').value) || settings.minStockAlert
        });
        
        saveData();
        renderAll();
        closeModal('addProductModal');
        showToast('✅ تم إضافة المنتج بنجاح');
    }
    
    function editProduct(id) {
        const product = products.find(p => p.id === id);
        if (!product) return;
        
        currentEditId = id;
        document.getElementById('editName').value = product.name;
        document.getElementById('editBarcode').value = product.barcode || '';
        document.getElementById('editPrice').value = product.price;
        document.getElementById('editQuantity').value = product.quantity;
        document.getElementById('editMinStock').value = product.minStock;
        document.getElementById('editProductModal').classList.add('show');
    }
    
    function updateProduct() {
        const product = products.find(p => p.id === currentEditId);
        if (!product) return;
        
        product.name = document.getElementById('editName').value.trim();
        product.barcode = document.getElementById('editBarcode').value.trim();
        product.price = parseFloat(document.getElementById('editPrice').value);
        product.quantity = parseInt(document.getElementById('editQuantity').value);
        product.minStock = parseInt(document.getElementById('editMinStock').value);
        
        saveData();
        renderAll();
        closeModal('editProductModal');
        showToast('✅ تم تعديل المنتج بنجاح');
    }
    
    function deleteProduct(id) {
        if (confirm('هل تريد حذف هذا المنتج نهائياً؟')) {
            products = products.filter(p => p.id !== id);
            saveData();
            renderAll();
            showToast('🗑️ تم حذف المنتج');
        }
    }
    
    // ========== سلة المبيعات ==========
    function addToCart(productId) {
        const product = products.find(p => p.id === productId);
        const qtyInput = document.getElementById(`posQty_${productId}`);
        const qty = parseInt(qtyInput?.value) || 1;
        
        if (!product || qty > product.quantity) {
            alert('الكمية المطلوبة غير متوفرة');
            return;
        }
        
        const existing = cart.find(c => c.id === productId);
        if (existing) {
            existing.qty += qty;
        } else {
            cart.push({ ...product, qty });
        }
        
        updateCartDisplay();
        renderPOS();
        showToast(`✅ تمت إضافة ${product.name} ×${qty}`);
    }
    
    function updateCartDisplay() {
        const total = cart.reduce((sum, c) => sum + (c.price * c.qty), 0);
        const count = cart.reduce((sum, c) => sum + c.qty, 0);
        
        document.getElementById('cartCount').textContent = count;
        document.getElementById('cartTotal').textContent = total.toLocaleString('en');
    }
    
    function showCartModal() {
        if (cart.length === 0) {
            alert('السلة فارغة');
            return;
        }
        
        const total = cart.reduce((sum, c) => sum + (c.price * c.qty), 0);
        
        document.getElementById('cartItemsList').innerHTML = cart.map((item, i) => `
            <div class="cart-item">
                <div>
                    <div style="font-weight: 600;">${item.name}</div>
                    <div style="font-size: 12px; color: #718096;">${item.price.toLocaleString('en')} دج × ${item.qty}</div>
                </div>
                <div>
                    <span style="font-weight: 700;">${(item.price * item.qty).toLocaleString('en')} دج</span>
                    <button class="btn btn-danger btn-sm" onclick="removeFromCart(${i})" style="margin-right: 8px;">
                        <i class="fas fa-times"></i>
                    </button>
                </div>
            </div>
        `).join('');
        
        document.getElementById('cartModalTotal').textContent = total.toLocaleString('en');
        document.getElementById('cartModal').classList.add('show');
    }
    
    function removeFromCart(index) {
        cart.splice(index, 1);
        updateCartDisplay();
        showCartModal();
        renderPOS();
    }
    
    function clearCart() {
        if (confirm('هل تريد إفراغ السلة؟')) {
            cart = [];
            updateCartDisplay();
            closeModal('cartModal');
            renderPOS();
        }
    }
    
    function completeSale() {
        if (cart.length === 0) {
            alert('السلة فارغة');
            return;
        }
        
        // خصم الكميات
        for (const item of cart) {
            const product = products.find(p => p.id === item.id);
            if (product) {
                product.quantity -= item.qty;
            }
        }
        
        const total = cart.reduce((sum, c) => sum + (c.price * c.qty), 0);
        const customerName = document.getElementById('customerName').value.trim();
        
        // تسجيل البيع
        sales.unshift({
            id: Date.now(),
            date: new Date().toISOString(),
            items: cart.map(c => ({ name: c.name, qty: c.qty, price: c.price })),
            total,
            customer: customerName || null
        });
        
        // حفظ فقط آخر 100 عملية بيع
        if (sales.length > 100) sales.pop();
        
        cart = [];
        saveData();
        updateCartDisplay();
        closeModal('cartModal');
        renderAll();
        renderPOS();
        
        showToast(`✅ تمت عملية البيع بنجاح\nالمجموع: ${total.toLocaleString('en')} دج`);
    }
    
    // ========== إدارة الديون ==========
    function showAddDebtModal() {
        document.getElementById('debtClientName').value = '';
        document.getElementById('debtPhone').value = '';
        document.getElementById('debtAmount').value = '';
        document.getElementById('debtDueDate').value = '';
        document.getElementById('debtNotes').value = '';
        document.getElementById('addDebtModal').classList.add('show');
    }
    
    function addDebt() {
        const clientName = document.getElementById('debtClientName').value.trim();
        const amount = parseFloat(document.getElementById('debtAmount').value);
        
        if (!clientName || !amount) {
            alert('يرجى إدخال اسم الزبون والمبلغ');
            return;
        }
        
        debts.push({
            id: Date.now(),
            clientName,
            phone: document.getElementById('debtPhone').value.trim(),
            amount,
            paid: 0,
            dueDate: document.getElementById('debtDueDate').value,
            notes: document.getElementById('debtNotes').value.trim(),
            date: new Date().toISOString()
        });
        
        saveData();
        renderDebts();
        renderStats();
        closeModal('addDebtModal');
        showToast('✅ تم تسجيل الدين بنجاح');
    }
    
    function openPayDebtModal(debtId) {
        const debt = debts.find(d => d.id === debtId);
        if (!debt) return;
        
        document.getElementById('payDebtId').value = debtId;
        const remaining = debt.amount - (debt.paid || 0);
        document.getElementById('debtInfo').innerHTML = `
            <div><strong>${debt.clientName}</strong></div>
            <div>المبلغ الإجمالي: ${debt.amount.toLocaleString('en')} دج</div>
            <div>المدفوع: ${(debt.paid || 0).toLocaleString('en')} دج</div>
            <div style="color: #f56565; font-size: 18px;">المتبقي: ${remaining.toLocaleString('en')} دج</div>
        `;
        document.getElementById('paymentAmount').value = remaining;
        document.getElementById('payDebtModal').classList.add('show');
    }
    
    function recordPayment() {
        const debtId = parseInt(document.getElementById('payDebtId').value);
        const debt = debts.find(d => d.id === debtId);
        if (!debt) return;
        
        const amount = parseFloat(document.getElementById('paymentAmount').value);
        const remaining = debt.amount - (debt.paid || 0);
        
        if (!amount || amount <= 0) {
            alert('يرجى إدخال مبلغ صحيح');
            return;
        }
        
        if (amount > remaining) {
            alert(`المبلغ المطلوب أكبر من المتبقي (${remaining.toLocaleString('en')} دج)`);
            return;
        }
        
        debt.paid = (debt.paid || 0) + amount;
        
        saveData();
        renderDebts();
        renderStats();
        closeModal('payDebtModal');
        
        if (debt.paid >= debt.amount) {
            showToast(`✅ تم تسديد الدين بالكامل`);
        } else {
            showToast(`✅ تم تسجيل دفعة بقيمة ${amount.toLocaleString('en')} دج`);
        }
    }
    
    function deleteDebt(debtId) {
        if (confirm('هل تريد حذف هذا الدين؟')) {
            debts = debts.filter(d => d.id !== debtId);
            saveData();
            renderDebts();
            renderStats();
        }
    }
    
    // ========== التقارير ==========
    function renderReports() {
        const period = document.getElementById('reportPeriod').value;
        let filteredSales = [...sales];
        
        const now = new Date();
        const today = new Date(now.getFullYear(), now.getMonth(), now.getDate());
        
        if (period === 'today') {
            filteredSales = sales.filter(s => new Date(s.date) >= today);
        } else if (period === 'week') {
            const weekAgo = new Date(today.getTime() - 7 * 24 * 60 * 60 * 1000);
            filteredSales = sales.filter(s => new Date(s.date) >= weekAgo);
        } else if (period === 'month') {
            const monthAgo = new Date(today.getTime() - 30 * 24 * 60 * 60 * 1000);
            filteredSales = sales.filter(s => new Date(s.date) >= monthAgo);
        }
        
        const totalSales = filteredSales.reduce((sum, s) => sum + s.total, 0);
        const avgSale = filteredSales.length > 0 ? totalSales / filteredSales.length : 0;
        
        document.getElementById('salesStats').innerHTML = `
            <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 12px;">
                <div style="background: #f7fafc; padding: 12px; border-radius: 12px; text-align: center;">
                    <div style="font-size: 12px; color: #718096;">عدد الفواتير</div>
                    <div style="font-size: 24px; font-weight: 800;">${filteredSales.length}</div>
                </div>
                <div style="background: #f7fafc; padding: 12px; border-radius: 12px; text-align: center;">
                    <div style="font-size: 12px; color: #718096;">إجمالي المبيعات</div>
                    <div style="font-size: 24px; font-weight: 800; color: #667eea;">${totalSales.toLocaleString('en')} دج</div>
                </div>
                <div style="background: #f7fafc; padding: 12px; border-radius: 12px; text-align: center;">
                    <div style="font-size: 12px; color: #718096;">متوسط الفاتورة</div>
                    <div style="font-size: 24px; font-weight: 800;">${Math.round(avgSale).toLocaleString('en')} دج</div>
                </div>
                <div style="background: #f7fafc; padding: 12px; border-radius: 12px; text-align: center;">
                    <div style="font-size: 12px; color: #718096;">أعلى فاتورة</div>
                    <div style="font-size: 24px; font-weight: 800;">${Math.max(...filteredSales.map(s => s.total), 0).toLocaleString('en')} دج</div>
                </div>
            </div>
        `;
        
        // أفضل المنتجات مبيعاً
        const productSales = {};
        filteredSales.forEach(sale => {
            sale.items.forEach(item => {
                if (!productSales[item.name]) productSales[item.name] = 0;
                productSales[item.name] += item.qty;
            });
        });
        
        const topProducts = Object.entries(productSales)
            .sort((a, b) => b[1] - a[1])
            .slice(0, 5);
        
        if (topProducts.length === 0) {
            document.getElementById('topProducts').innerHTML = '<div style="text-align: center; color: #a0aec0;">لا توجد مبيعات في هذه الفترة</div>';
        } else {
            document.getElementById('topProducts').innerHTML = topProducts.map(([name, qty]) => `
                <div style="display: flex; justify-content: space-between; padding: 8px 0; border-bottom: 1px solid #e2e8f0;">
                    <span>${name}</span>
                    <span style="font-weight: 700; color: #667eea;">${qty} وحدة</span>
                </div>
            `).join('');
        }
    }
    
    // ========== التصدير والنسخ الاحتياطي ==========
    function exportCSV() {
        let csv = 'التاريخ,الزبون,المنتجات,المجموع (دج)\n';
        sales.forEach(sale => {
            const productsList = sale.items.map(i => `${i.name} (${i.qty})`).join(', ');
            csv += `"${new Date(sale.date).toLocaleString('ar')}","${sale.customer || '-'}","${productsList}",${sale.total}\n`;
        });
        
        const blob = new Blob(['\uFEFF' + csv], { type: 'text/csv;charset=utf-8' });
        const link = document.createElement('a');
        link.href = URL.createObjectURL(blob);
        link.download = `ifri_sales_${new Date().toISOString().slice(0, 10)}.csv`;
        link.click();
        URL.revokeObjectURL(link.href);
        
        showToast('📊 تم تصدير التقرير بنجاح');
    }
    
    function backupData() {
        const data = { products, sales, debts, settings };
        const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });
        const link = document.createElement('a');
        link.href = URL.createObjectURL(blob);
        link.download = `ifri_backup_${new Date().toISOString().slice(0, 10)}.json`;
        link.click();
        URL.revokeObjectURL(link.href);
        showToast('💾 تم عمل نسخة احتياطية');
    }
    
    function restoreData() {
        const input = document.createElement('input');
        input.type = 'file';
        input.accept = 'application/json';
        input.onchange = (e) => {
            const file = e.target.files[0];
            if (!file) return;
            
            const reader = new FileReader();
            reader.onload = (ev) => {
                try {
                    const data = JSON.parse(ev.target.result);
                    if (data.products) products = data.products;
                    if (data.sales) sales = data.sales;
                    if (data.debts) debts = data.debts;
                    if (data.settings) settings = { ...settings, ...data.settings };
                    
                    saveData();
                    renderAll();
                    showToast('✅ تم استعادة البيانات بنجاح');
                } catch(err) {
                    alert('الملف غير صالح');
                }
            };
            reader.readAsText(file);
        };
        input.click();
    }
    
    function resetAllData() {
        if (confirm('⚠️ تحذير: سيتم مسح جميع البيانات نهائياً. هل أنت متأكد؟')) {
            localStorage.clear();
            products = [];
            sales = [];
            debts = [];
            cart = [];
            loadData();
            renderAll();
            showToast('🗑️ تم مسح جميع البيانات');
        }
    }
    
    function saveSettings() {
        settings.minStockAlert = parseInt(document.getElementById('minStockAlert').value);
        saveData();
        renderAlerts();
        renderProducts();
        showToast('⚙️ تم حفظ الإعدادات');
    }
    
    // ========== تغيير كلمة المرور ==========
    function changePassword() {
        const oldPass = document.getElementById('oldPassword').value;
        const newPass = document.getElementById('newPassword').value;
        const confirmPass = document.getElementById('confirmPassword').value;
        
        if (oldPass !== settings.password) {
            alert('الكود الحالي غير صحيح');
            return;
        }
        
        if (newPass.length < 4) {
            alert('الكود الجديد يجب أن يكون 4 أرقام على الأقل');
            return;
        }
        
        if (newPass !== confirmPass) {
            alert('الكود الجديد وتأكيده غير متطابقين');
            return;
        }
        
        settings.password = newPass;
        saveData();
        
        document.getElementById('oldPassword').value = '';
        document.getElementById('newPassword').value = '';
        document.getElementById('confirmPassword').value = '';
        
        alert('✅ تم تغيير الكود بنجاح');
    }
    
    // ========== تسجيل الدخول ==========
    function checkLogin() {
        const password = document.getElementById('loginPassword').value;
        if (password === settings.password) {
            document.getElementById('loginScreen').style.display = 'none';
            document.getElementById('appContainer').classList.add('visible');
        } else {
            alert('الكود غير صحيح');
            document.getElementById('loginPassword').value = '';
        }
    }
    
    function logout() {
        document.getElementById('loginScreen').style.display = 'flex';
        document.getElementById('appContainer').classList.remove('visible');
        document.getElementById('loginPassword').value = '';
    }
    
    // ========== التنقل بين الصفحات ==========
    function switchPage(pageName) {
        document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
        document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
        
        document.getElementById(pageName + 'Page').classList.add('active');
        event.target.closest('.nav-item').classList.add('active');
        
        if (pageName === 'reports') renderReports();
    }
    
    function closeModal(modalId) {
        document.getElementById(modalId).classList.remove('show');
    }
    
    function showToast(message) {
        const toast = document.createElement('div');
        toast.style.cssText = 'position: fixed; bottom: 100px; left: 50%; transform: translateX(-50%); background: #333; color: white; padding: 10px 20px; border-radius: 30px; font-size: 13px; z-index: 10000; max-width: 90%; text-align: center;';
        toast.innerHTML = message;
        document.body.appendChild(toast);
        setTimeout(() => toast.remove(), 2000);
    }
    
    // ========== تشغيل التطبيق ==========
    loadData();
    
    // إظهار التطبيق (شاشة الدخول تظهر أولاً)
    document.getElementById('appContainer').classList.add('visible');
    document.getElementById('loginScreen').style.display = 'flex';
    document.getElementById('appContainer').classList.remove('visible');
    
    // منع التحديث بالـ F5
    document.addEventListener('keydown', (e) => {
        if (e.key === 'F5' || (e.ctrlKey && e.key === 'r')) {
            e.preventDefault();
            if (confirm('هل تريد تحديث التطبيق؟')) location.reload();
        }
    });
</script>

</body>
</html>
