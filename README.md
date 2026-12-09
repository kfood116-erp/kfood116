<!DOCTYPE html>
<html lang="km">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kfood 116 - ប្រព័ន្ធគ្រប់គ្រងអាជីវកម្ម ស្តុក និងគណនេយ្យស្តង់ដារ</title>
    <link id="appFavicon" rel="icon" type="image/svg+xml" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><rect width='100' height='100' rx='22' fill='%231e3a8a'/><text x='50' y='45' font-size='25' text-anchor='middle' fill='%23facc15' font-family='sans-serif' font-weight='bold'>Kfood</text><text x='50' y='78' font-size='32' text-anchor='middle' fill='white' font-family='sans-serif' font-weight='bold'>116</text></svg>">
    <link id="appleTouchIcon" rel="apple-touch-icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><rect width='100' height='100' rx='22' fill='%231e3a8a'/><text x='50' y='45' font-size='25' text-anchor='middle' fill='%23facc15' font-family='sans-serif' font-weight='bold'>Kfood</text><text x='50' y='78' font-size='32' text-anchor='middle' fill='white' font-family='sans-serif' font-weight='bold'>116</text></svg>">
    <meta name="theme-color" content="#1e3a8a">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="Kfood 116">
    <link id="pwaManifestLink" rel="manifest" href="">

    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Battambang:wght@400;700&family=Kantumruy+Pro:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Kantumruy Pro', 'Battambang', sans-serif;
            background-color: #f8fafc;
            color: #1e293b;
        }
        .glass-nav {
            background: linear-gradient(135deg, #0f172a 0%, #1e3a8a 60%, #1d4ed8 100%);
        }
        .nav-pill-active {
            background-color: #1e40af;
            color: #ffffff;
            box-shadow: 0 4px 12px -2px rgba(30, 64, 175, 0.35);
        }
        .card-elevated {
            background: #ffffff;
            border: 1px solid #e2e8f0;
            box-shadow: 0 1px 3px 0 rgba(15, 23, 42, 0.04), 0 1px 2px -1px rgba(15, 23, 42, 0.03);
            transition: all 0.2s ease;
        }
        .card-elevated:hover {
            box-shadow: 0 10px 25px -5px rgba(15, 23, 42, 0.07), 0 4px 10px -6px rgba(15, 23, 42, 0.04);
        }
        @media print {
            body * { visibility: hidden; }
            #printableInvoiceArea, #printableInvoiceArea * { visibility: visible; }
            #printableInvoiceArea {
                position: fixed;
                left: 0;
                top: 0;
                width: 100%;
                background: white !important;
                padding: 20px !important;
                border: none !important;
                box-shadow: none !important;
            }
        }
    </style>
</head>
<body class="antialiased">
    <!-- Top Executive Navbar -->
    <header class="glass-nav text-white sticky top-0 z-40 shadow-lg">
        <div class="max-w-7xl mx-auto px-4 py-3 flex flex-wrap justify-between items-center gap-3">
            <div class="flex items-center gap-3">
                <div class="relative group cursor-pointer" onclick="document.getElementById('logoInput').click()" title="ចុចដើម្បីប្តូរ Icon / Logo ផ្ទាល់ខ្លួន">
                    <div id="brandLogoContainer" class="w-11 h-11 rounded-2xl bg-white text-blue-900 flex flex-col items-center justify-center font-extrabold shadow-md overflow-hidden border-2 border-amber-400">
                        <span class="text-[10px] leading-none tracking-tight text-blue-900">Kfood</span>
                        <span class="text-sm leading-none text-rose-600 mt-0.5">116</span>
                    </div>
                    <span class="absolute -bottom-1 -right-1 bg-amber-400 text-slate-900 text-[9px] px-1.5 py-0.5 rounded-full font-bold shadow">📷</span>
                    <input type="file" id="logoInput" class="hidden" accept="image/*" onchange="uploadCustomLogo(event)">
                </div>
                <div>
                    <div class="flex items-center gap-2">
                        <h1 class="text-base md:text-xl font-bold tracking-tight">Kfood 116 Enterprise</h1>
                        <span class="hidden sm:inline-block text-[10px] uppercase tracking-wider bg-amber-400/20 text-amber-300 border border-amber-400/40 px-2 py-0.5 rounded-full font-semibold">PRO ERP +1</span>
                    </div>
                    <p class="text-[11px] text-blue-200">ប្រព័ន្ធគ្រប់គ្រងការលក់ ស្តុក & គណនេយ្យស្តង់ដារ (៛ ជាគោល)</p>
                </div>
            </div>

            <!-- ACLEDA Exchange Rate Bar -->
            <div class="flex flex-wrap items-center bg-slate-900/60 backdrop-blur border border-blue-400/30 rounded-xl px-3 py-1.5 text-xs gap-2">
                <span class="text-amber-300 font-bold whitespace-nowrap">🏦 ACLEDA: $1 =</span>
                <input type="number" id="exchangeRateInput" value="4050" min="1000" step="1" onchange="updateExchangeRate()" class="w-16 bg-white text-slate-900 font-bold rounded-lg px-1.5 py-0.5 text-center focus:outline-none">
                <span class="font-bold">៛</span>
                <button type="button" onclick="fetchAcledaRate()" id="btnSyncAcleda" class="bg-amber-400 hover:bg-amber-300 text-slate-950 font-bold px-2.5 py-1 rounded-lg text-[11px] transition">🔄 ហាងឆេង</button>
                <a href="https://www.acledabank.com.kh/kh/khm/ps_cmexrate" target="_blank" rel="noopener noreferrer" class="text-blue-200 hover:text-white underline text-[10px]">ACLEDA↗</a>
            </div>

            <!-- Action Controls -->
            <div class="flex items-center gap-1.5 md:gap-2">
                <button id="btnInstallPwa" type="button" onclick="triggerPwaInstall()" class="bg-amber-400 hover:bg-amber-300 text-slate-950 font-bold text-xs px-3 py-1.5 rounded-xl shadow transition">📲 ដំឡើង App</button>
                <button onclick="openSettingsModal()" class="bg-white/10 hover:bg-white/20 text-white text-xs px-3 py-1.5 rounded-xl border border-white/20 font-medium flex items-center gap-1">
                    <span>⚙️ ការកំណត់ & Cloud</span>
                </button>
                <button onclick="exportData()" class="bg-blue-600 hover:bg-blue-500 text-xs px-2.5 py-1.5 rounded-xl border border-blue-400/50">បម្រុងទុក</button>
                <label class="bg-blue-600 hover:bg-blue-500 text-xs px-2.5 py-1.5 rounded-xl border border-blue-400/50 cursor-pointer">
                    ទាញចូល
                    <input type="file" id="importFile" class="hidden" accept=".json" onchange="importData(event)">
                </label>
            </div>
        </div>
    </header>

    <main class="max-w-7xl mx-auto px-4 py-6">
        <!-- Executive KPI Summary Cards -->
        <section class="grid grid-cols-2 lg:grid-cols-5 gap-3 md:gap-4 mb-6">
            <div class="card-elevated rounded-2xl p-4 border-l-4 border-emerald-500">
                <div class="flex justify-between items-start">
                    <p class="text-xs font-medium text-slate-500">ចំណូលបានទទួលជាក់ស្តែង</p>
                    <span class="text-emerald-600 bg-emerald-50 p-1.5 rounded-lg text-xs">💰</span>
                </div>
                <p id="statRevenueKhr" class="text-lg md:text-2xl font-bold text-emerald-600 mt-1.5">0 ៛</p>
                <p id="statRevenueUsd" class="text-xs font-semibold text-slate-400 mt-0.5">$0.00</p>
            </div>

            <div class="card-elevated rounded-2xl p-4 border-l-4 border-rose-500">
                <div class="flex justify-between items-start">
                    <p class="text-xs font-medium text-slate-500">ចំណាយប្រតិបត្តិការសរុប</p>
                    <span class="text-rose-600 bg-rose-50 p-1.5 rounded-lg text-xs">📉</span>
                </div>
                <p id="statExpenseKhr" class="text-lg md:text-2xl font-bold text-rose-600 mt-1.5">0 ៛</p>
                <p id="statExpenseUsd" class="text-xs font-semibold text-slate-400 mt-0.5">$0.00</p>
            </div>

            <div class="card-elevated rounded-2xl p-4 border-l-4 border-amber-500">
                <div class="flex justify-between items-start">
                    <p class="text-xs font-medium text-slate-500">ប្រាក់អតិថិជននៅជំពាក់សរុប</p>
                    <span class="text-amber-600 bg-amber-50 p-1.5 rounded-lg text-xs">⏳</span>
                </div>
                <p id="statDebtKhr" class="text-lg md:text-2xl font-bold text-amber-600 mt-1.5">0 ៛</p>
                <p id="statDebtUsd" class="text-xs font-semibold text-slate-400 mt-0.5">$0.00</p>
            </div>

            <div class="card-elevated rounded-2xl p-4 border-l-4 border-indigo-500">
                <div class="flex justify-between items-start">
                    <p class="text-xs font-medium text-slate-500">ភ្ញៀវកម្មង់ម្តងទៀត (Repeat)</p>
                    <span class="text-indigo-600 bg-indigo-50 p-1.5 rounded-lg text-xs">🔁</span>
                </div>
                <p id="dashRepeatSummary" class="text-base md:text-xl font-bold text-indigo-700 mt-1.5">0 នាក់ / 0 ដង</p>
                <p id="dashRepeatMonthSub" class="text-[11px] font-semibold text-emerald-700 mt-0.5">ខែនេះ: 0 ដង</p>
            </div>

            <div class="col-span-2 lg:col-span-1 card-elevated rounded-2xl p-4 border-l-4 border-purple-500">
                <div class="flex justify-between items-start">
                    <p class="text-xs font-medium text-slate-500">ស្តុក Alert / ផុតកំណត់</p>
                    <span class="text-purple-600 bg-purple-50 p-1.5 rounded-lg text-xs">📦</span>
                </div>
                <p id="statStockAlerts" class="text-base md:text-xl font-bold text-purple-700 mt-1.5">0 ជិតអស់ / 0 ផុត</p>
                <p id="rateInfoSub" class="text-[11px] font-medium text-blue-700 mt-0.5">ACLEDA: $1 = 4,050 ៛</p>
            </div>
        </section>

        <!-- Modern Navigation Pills -->
        <nav class="bg-white p-1.5 rounded-2xl border border-slate-200 shadow-xs mb-6 flex overflow-x-auto gap-1.5">
            <button type="button" onclick="switchTab('dashboard')" id="tab-dashboard" class="px-4 py-2.5 rounded-xl text-xs md:text-sm font-semibold nav-pill-active whitespace-nowrap transition">📈 ផ្ទាំងវិភាគ (Dashboard)</button>
            <button type="button" onclick="switchTab('sales')" id="tab-sales" class="px-4 py-2.5 rounded-xl text-xs md:text-sm font-semibold text-slate-600 hover:bg-slate-100 whitespace-nowrap transition">🛒 ការលក់ & បង់រំលោះ</button>
            <button type="button" onclick="switchTab('customers')" id="tab-customers" class="px-4 py-2.5 rounded-xl text-xs md:text-sm font-semibold text-slate-600 hover:bg-slate-100 whitespace-nowrap transition">👥 ម៉ូយប្រចាំ & កូតា</button>
            <button type="button" onclick="switchTab('stock')" id="tab-stock" class="px-4 py-2.5 rounded-xl text-xs md:text-sm font-semibold text-slate-600 hover:bg-slate-100 whitespace-nowrap transition">📦 ស្តុក Lot/EXP & បិទស្តុក</button>
            <button type="button" onclick="switchTab('finance')" id="tab-finance" class="px-4 py-2.5 rounded-xl text-xs md:text-sm font-semibold text-slate-600 hover:bg-slate-100 whitespace-nowrap transition">📊 គណនេយ្យ ខែ/ឆ្នាំ</button>
        </nav>

        <!-- TAB 0: EXECUTIVE ANALYTICS DASHBOARD -->
        <div id="view-dashboard" class="space-y-6">
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <div class="lg:col-span-2 card-elevated rounded-2xl p-5">
                    <div class="flex justify-between items-center mb-4">
                        <div>
                            <h3 class="text-base font-bold text-slate-800">ក្រាហ្វិកប្រៀបធៀប ចំណូល vs ចំណាយ (៦ ខែចុងក្រោយ)</h3>
                            <p class="text-xs text-slate-500">គិតជាប្រាក់រៀល (៛) ផ្អែកលើទិន្នន័យជាក់ស្តែងក្នុងប្រព័ន្ធ</p>
                        </div>
                    </div>
                    <div class="h-64">
                        <canvas id="incomeExpenseChart"></canvas>
                    </div>
                </div>

                <div class="card-elevated rounded-2xl p-5">
                    <h3 class="text-base font-bold text-slate-800 mb-1">មុខទំនិញលក់ដាច់បំផុត</h3>
                    <p class="text-xs text-slate-500 mb-4">គិតតាមចំណូលលក់សរុប (៛)</p>
                    <div class="h-64 flex items-center justify-center">
                        <canvas id="topProductsChart"></canvas>
                    </div>
                </div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                <div class="card-elevated rounded-2xl p-5">
                    <div class="flex justify-between items-center mb-3">
                        <h3 class="text-sm font-bold text-slate-800">⏳ បញ្ជីអតិថិជននៅជំពាក់ប្រាក់ (Accounts Receivable)</h3>
                        <button type="button" onclick="switchTab('sales')" class="text-xs text-blue-600 hover:underline font-semibold">មើលទាំងអស់ →</button>
                    </div>
                    <div id="dashboardDebtList" class="space-y-2 text-xs"></div>
                </div>

                <div class="card-elevated rounded-2xl p-5">
                    <div class="flex justify-between items-center mb-3">
                        <h3 class="text-sm font-bold text-slate-800">🚨 ការជូនដំណឹងស្តុក & ថ្ងៃផុតកំណត់ (Stock & EXP Alerts)</h3>
                        <button type="button" onclick="switchTab('stock')" class="text-xs text-blue-600 hover:underline font-semibold">គ្រប់គ្រងស្តុក →</button>
                    </div>
                    <div id="dashboardStockList" class="space-y-2 text-xs"></div>
                </div>
            </div>
        </div>

        <!-- TAB 1: SALES -->
        <div id="view-sales" class="card-elevated rounded-2xl p-4 md:p-6 hidden">
            <div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-3 mb-4">
                <div>
                    <h2 class="text-base md:text-lg font-bold text-slate-800">បញ្ជីការលក់ និងការទូទាត់ (Partial / Full Payment)</h2>
                    <p class="text-xs text-slate-500">គណនាប្រាក់បង់មុន (Paid) និងប្រាក់នៅជំពាក់សល់ (Balance Due) ដោយស្វ័យប្រវត្តិ</p>
                </div>
                <div class="flex flex-wrap gap-2 w-full md:w-auto">
                    <button type="button" onclick="exportSalesCsv()" class="flex-1 md:flex-none justify-center bg-emerald-600 hover:bg-emerald-700 text-white px-3.5 py-2 rounded-xl text-xs font-semibold flex items-center gap-1 shadow-xs">
                        <span>📥 Export Excel (CSV)</span>
                    </button>
                    <button type="button" onclick="openSaleModal()" class="flex-1 md:flex-none justify-center bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-xl text-sm font-semibold flex items-center gap-1 shadow">
                        <span>+ កត់ត្រាការលក់ថ្មី</span>
                    </button>
                </div>
            </div>

            <div class="flex flex-wrap gap-2 mb-4">
                <input type="text" id="searchSalesInput" onkeyup="renderSales()" placeholder="🔍 ស្វែងរកវិក្កយបត្រ, ឈ្មោះភ្ញៀវ, ទំនិញ..." class="border border-slate-200 rounded-xl px-3 py-2 text-xs w-full sm:w-64 focus:outline-none focus:ring-2 focus:ring-blue-500">
                <select id="filterSalePaymentStatus" onchange="renderSales()" class="border border-slate-200 rounded-xl px-3 py-2 text-xs bg-slate-50 font-medium">
                    <option value="all">ស្ថានភាពបង់ប្រាក់ទាំងអស់</option>
                    <option value="paid">បង់រួចរាល់ (Paid)</option>
                    <option value="partial">បង់ខ្លះ / នៅសល់ (Partial)</option>
                    <option value="unpaid">មិនទាន់បង់ / ជំពាក់ (Unpaid)</option>
                </select>
            </div>

            <div class="overflow-x-auto">
                <table class="w-full text-left border-collapse text-sm">
                    <thead>
                        <tr class="bg-slate-100 text-slate-600 border-b text-xs uppercase">
                            <th class="p-3">លេខកូដ / ថ្ងៃ</th>
                            <th class="p-3">អតិថិជន</th>
                            <th class="p-3">មុខទំនិញ</th>
                            <th class="p-3">តម្លៃសរុប (៛ / $)</th>
                            <th class="p-3">បានបង់ / នៅសល់</th>
                            <th class="p-3">ដឹកជញ្ជូន</th>
                            <th class="p-3 text-center">សកម្មភាព</th>
                        </tr>
                    </thead>
                    <tbody id="salesTableBody" class="divide-y divide-slate-100"></tbody>
                </table>
            </div>
        </div>

        <!-- TAB 2: CUSTOMERS -->
        <div id="view-customers" class="card-elevated rounded-2xl p-4 md:p-6 hidden">
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 mb-4">
                <div class="bg-indigo-50 border border-indigo-200 rounded-xl p-3">
                    <p class="text-xs text-indigo-700 font-medium">ភ្ញៀវកម្មង់សរុប (ទាំងអស់)</p>
                    <p id="statTotalCustomerOrders" class="text-lg md:text-xl font-bold text-indigo-800 mt-0.5">0 ដង</p>
                </div>
                <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-3">
                    <p class="text-xs text-emerald-700 font-medium">ភ្ញៀវកម្មង់ម្តងទៀត (≥ ២ ដង)</p>
                    <p id="statRepeatCustomersCount" class="text-lg md:text-xl font-bold text-emerald-700 mt-0.5">0 នាក់</p>
                </div>
                <div class="bg-amber-50 border border-amber-200 rounded-xl p-3">
                    <p class="text-xs text-amber-800 font-medium">កម្មង់ម្តងទៀតសរុប</p>
                    <p id="statRepeatOrdersTotal" class="text-lg md:text-xl font-bold text-amber-800 mt-0.5">0 ដង</p>
                </div>
                <div class="bg-sky-50 border border-sky-200 rounded-xl p-3">
                    <p id="statMonthRepeatLabel" class="text-xs text-sky-800 font-medium">កម្មង់ម្តងទៀតក្នុងខែ</p>
                    <p id="statMonthRepeatOrders" class="text-lg md:text-xl font-bold text-sky-700 mt-0.5">0 នាក់ / 0 ដង</p>
                </div>
            </div>

            <div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-3 mb-4">
                <div class="flex flex-col sm:flex-row gap-2 w-full md:w-auto">
                    <input type="text" id="searchCustomer" onkeyup="renderCustomers()" placeholder="🔍 ស្វែងរកឈ្មោះ, លេខទូរស័ព្ទ, ខេត្ត..." class="border border-slate-200 rounded-xl px-3.5 py-2 text-sm w-full sm:w-64 focus:outline-none focus:ring-2 focus:ring-blue-500">
                    <input type="month" id="customerQuotaMonth" onchange="renderCustomers()" class="border border-slate-200 rounded-xl px-3 py-2 text-sm bg-slate-50">
                    <select id="filterRepeatCustomer" onchange="renderCustomers()" class="border border-slate-200 rounded-xl px-3 py-2 text-sm bg-slate-50 font-medium">
                        <option value="all">ភ្ញៀវទាំងអស់</option>
                        <option value="repeat">តែភ្ញៀវកម្មង់ម្តងទៀត (≥ ២ ដង)</option>
                    </select>
                </div>
                <button type="button" onclick="openCustomerModal()" class="w-full md:w-auto justify-center bg-emerald-600 hover:bg-emerald-700 text-white px-4 py-2.5 rounded-xl text-sm font-semibold flex items-center gap-1 shadow">
                    <span>+ បន្ថែមភ្ញៀវ / ម៉ូយថ្មី</span>
                </button>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4" id="customersGrid"></div>
        </div>

        <!-- TAB 3: STOCK -->
        <div id="view-stock" class="card-elevated rounded-2xl p-4 md:p-6 hidden">
            <div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-3 mb-4">
                <div>
                    <h2 class="text-base md:text-lg font-bold text-slate-800">បញ្ជីស្តុកទំនិញ Lot/Batch ថ្ងៃផុតកំណត់ និងការបិទស្តុក</h2>
                    <p class="text-xs text-slate-500">តាមដានថ្លៃដើម (COGS) លេខឡូតិ៍ (Lot) ថ្ងៃផុតកំណត់ (EXP) និងតម្លៃស្តុកសរុប</p>
                </div>
                <div class="flex flex-wrap items-center gap-2 w-full md:w-auto">
                    <div class="flex items-center bg-amber-50 border border-amber-300 rounded-xl px-2.5 py-1.5 text-xs gap-1.5">
                        <span class="text-amber-900 font-semibold whitespace-nowrap">🔔 Alert ស្តុក ≤</span>
                        <input type="number" id="stockAlertThresholdInput" value="10" min="0" step="1" onchange="updateStockAlertThreshold()" class="w-14 bg-white text-slate-900 font-bold rounded px-1.5 py-0.5 text-center border border-amber-200 focus:outline-none">
                    </div>
                    <button type="button" onclick="openProductModal()" class="flex-1 md:flex-none justify-center bg-indigo-600 hover:bg-indigo-700 text-white px-4 py-2 rounded-xl text-sm font-semibold shadow">+ បន្ថែមទំនិញ</button>
                    <button type="button" onclick="openCloseStockModal()" class="flex-1 md:flex-none justify-center bg-amber-600 hover:bg-amber-700 text-white px-4 py-2 rounded-xl text-sm font-semibold shadow">📋 បិទស្តុក</button>
                </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 mb-3">
                <div class="bg-slate-50 border border-slate-200 rounded-xl p-3">
                    <p class="text-xs text-slate-500">តម្លៃស្តុកសរុប (គិតតាមតម្លៃដើម)</p>
                    <p id="statTotalStockCostKhr" class="text-lg font-bold text-slate-800 mt-0.5">0 ៛</p>
                    <p id="statTotalStockCostUsd" class="text-xs text-slate-500">$0.00</p>
                </div>
                <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-3">
                    <p class="text-xs text-emerald-700">តម្លៃប៉ាន់ស្មានលក់ម៉ូយសរុប</p>
                    <p id="statTotalStockWholesaleKhr" class="text-lg font-bold text-emerald-700 mt-0.5">0 ៛</p>
                    <p id="statTotalStockWholesaleUsd" class="text-xs text-emerald-600">$0.00</p>
                </div>
                <div class="bg-blue-50 border border-blue-200 rounded-xl p-3">
                    <p class="text-xs text-blue-700">ចំណេញរំពឹងទុកពីស្តុកបច្ចុប្បន្ន</p>
                    <p id="statExpectedStockProfitKhr" class="text-lg font-bold text-blue-700 mt-0.5">0 ៛</p>
                    <p id="statExpectedStockProfitUsd" class="text-xs text-blue-600">$0.00</p>
                </div>
            </div>

            <!-- Category Stock Breakdown: ទឹកប្រឡាក់ & ទឹកលាប -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 mb-4">
                <div class="bg-indigo-50/70 border border-indigo-200 rounded-xl p-3 flex justify-between items-center">
                    <div>
                        <p class="text-xs font-bold text-indigo-900">🥣 ស្តុកប្រភេទ «ទឹកប្រឡាក់»</p>
                        <p id="statMarinateDetail" class="text-[11px] text-indigo-700 mt-0.5">0 មុខទំនិញ</p>
                    </div>
                    <div class="text-right">
                        <p id="statMarinateQty" class="text-base font-extrabold text-indigo-800">0</p>
                        <p id="statMarinateCost" class="text-[11px] text-slate-500">ដើម: 0 ៛</p>
                    </div>
                </div>
                <div class="bg-amber-50/70 border border-amber-200 rounded-xl p-3 flex justify-between items-center">
                    <div>
                        <p class="text-xs font-bold text-amber-900">🍯 ស្តុកប្រភេទ «ទឹកលាប»</p>
                        <p id="statGlazeDetail" class="text-[11px] text-amber-700 mt-0.5">0 មុខទំនិញ</p>
                    </div>
                    <div class="text-right">
                        <p id="statGlazeQty" class="text-base font-extrabold text-amber-800">0</p>
                        <p id="statGlazeCost" class="text-[11px] text-slate-500">ដើម: 0 ៛</p>
                    </div>
                </div>
            </div>

            <!-- Stock Type Filter Bar (Single Unified Combo Box) -->
            <div class="flex flex-wrap items-center gap-2 mb-3">
                <span class="text-xs font-semibold text-slate-600">ច្រោះមើលតាមប្រភេទ / មុខទំនិញ៖</span>
                <select id="filterStockProductType" onchange="renderStock()" class="border border-slate-200 rounded-xl px-3 py-1.5 text-xs bg-slate-50 font-semibold text-slate-700 min-w-[220px]">
                    <option value="all">មុខទំនិញទាំងអស់ (All)</option>
                    <option value="type:ទឹកប្រឡាក់">តែប្រភេទ «ទឹកប្រឡាក់»</option>
                    <option value="type:ទឹកលាប">តែប្រភេទ «ទឹកលាប»</option>
                </select>
            </div>

            <div id="stockAlertBanner" class="hidden mb-4 p-3.5 rounded-xl border border-rose-300 bg-rose-50 text-rose-900 text-xs md:text-sm"></div>

            <div class="overflow-x-auto mb-6">
                <table class="w-full text-left border-collapse text-sm">
                    <thead>
                        <tr class="bg-slate-100 text-slate-600 border-b text-xs uppercase">
                            <th class="p-3">មុខទំនិញ & Lot/EXP</th>
                            <th class="p-3">ខ្នាត</th>
                            <th class="p-3">តម្លៃដើម (៛ / $)</th>
                            <th class="p-3">តម្លៃម៉ូយ (៛ / $)</th>
                            <th class="p-3">តម្លៃរាយ (៛ / $)</th>
                            <th class="p-3">ស្តុកនៅសល់</th>
                            <th class="p-3 text-center">សកម្មភាព</th>
                        </tr>
                    </thead>
                    <tbody id="stockTableBody" class="divide-y divide-slate-100"></tbody>
                </table>
            </div>

            <div class="border-t border-slate-200 pt-4">
                <h3 class="text-sm font-bold text-slate-700 mb-3">ប្រវត្តិនៃការបិទស្តុក (Stock Closing Logs)</h3>
                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse text-xs">
                        <thead>
                            <tr class="bg-amber-50 text-amber-900 border-b">
                                <th class="p-2.5">កាលបរិច្ឆេទបិទស្តុក</th>
                                <th class="p-2.5">មុខទំនិញ</th>
                                <th class="p-2.5">ស្តុកក្នុងប្រព័ន្ធ</th>
                                <th class="p-2.5">ស្តុករាប់ជាក់ស្តែង</th>
                                <th class="p-2.5">លម្អៀង (+/-)</th>
                                <th class="p-2.5">កំណត់ចំណាំ</th>
                            </tr>
                        </thead>
                        <tbody id="stockClosingBody" class="divide-y"></tbody>
                    </table>
                </div>
            </div>
        </div>

        <!-- TAB 4: FINANCE -->
        <div id="view-finance" class="card-elevated rounded-2xl p-4 md:p-6 hidden">
            <div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-3 mb-5">
                <div class="flex flex-wrap items-center gap-2">
                    <select id="financePeriodType" onchange="toggleFinanceFilter()" class="border border-slate-200 rounded-xl px-3 py-2 text-sm font-semibold bg-slate-50">
                        <option value="month">របាយការណ៍ប្រចាំខែ</option>
                        <option value="year">របាយការណ៍ប្រចាំឆ្នាំ</option>
                    </select>
                    <input type="month" id="financeMonthInput" onchange="renderFinance()" class="border border-slate-200 rounded-xl px-3 py-2 text-sm">
                    <select id="financeYearInput" onchange="renderFinance()" class="border border-slate-200 rounded-xl px-3 py-2 text-sm hidden"></select>
                </div>
                <div class="flex flex-wrap gap-2 w-full md:w-auto">
                    <button type="button" onclick="exportFinanceCsv()" class="flex-1 md:flex-none justify-center bg-emerald-600 hover:bg-emerald-700 text-white px-3.5 py-2 rounded-xl text-xs font-semibold shadow-xs">
                        <span>📥 Export Excel (CSV)</span>
                    </button>
                    <button type="button" onclick="openExpenseModal()" class="flex-1 md:flex-none justify-center bg-rose-600 hover:bg-rose-700 text-white px-4 py-2 rounded-xl text-sm font-semibold shadow">
                        + កត់ត្រាចំណាយ / ចំណូល
                    </button>
                </div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-6">
                <div class="bg-emerald-50 border border-emerald-200 p-4 rounded-2xl">
                    <p class="text-xs text-emerald-800 font-medium">ចំណូលសរុប (ប្រាក់បានទទួលពីការលក់ + ចំណូលផ្សេងៗ)</p>
                    <p id="finTotalIncomeKhr" class="text-2xl font-bold text-emerald-700 mt-1">0 ៛</p>
                    <p id="finTotalIncomeUsd" class="text-sm font-semibold text-slate-600 mt-0.5">$0.00</p>
                </div>
                <div class="bg-rose-50 border border-rose-200 p-4 rounded-2xl">
                    <p class="text-xs text-rose-800 font-medium">ចំណាយសរុប (វត្ថុធាតុដើម, ដឹកជញ្ជូន, ផ្សេងៗ)</p>
                    <p id="finTotalExpenseKhr" class="text-2xl font-bold text-rose-700 mt-1">0 ៛</p>
                    <p id="finTotalExpenseUsd" class="text-sm font-semibold text-slate-600 mt-0.5">$0.00</p>
                </div>
                <div class="bg-blue-50 border border-blue-200 p-4 rounded-2xl">
                    <p class="text-xs text-blue-800 font-medium">ប្រាក់ចំណេញសុទ្ធ (Net Cash Profit)</p>
                    <p id="finNetProfitKhr" class="text-2xl font-bold text-blue-700 mt-1">0 ៛</p>
                    <p id="finNetProfitUsd" class="text-sm font-semibold text-slate-600 mt-0.5">$0.00</p>
                </div>
            </div>

            <h3 class="text-sm font-bold text-slate-700 mb-3">បញ្ជីកត់ត្រាចំណូល-ចំណាយលម្អិត</h3>
            <div class="overflow-x-auto">
                <table class="w-full text-left border-collapse text-sm">
                    <thead>
                        <tr class="bg-slate-100 text-slate-600 border-b text-xs uppercase">
                            <th class="p-3">ថ្ងៃខែ</th>
                            <th class="p-3">ប្រភេទ</th>
                            <th class="p-3">ផ្នែក / ប្រភេទចំណាយ</th>
                            <th class="p-3">បរិយាយ</th>
                            <th class="p-3">ទឹកប្រាក់ (៛ / $)</th>
                            <th class="p-3 text-center">សកម្មភាព</th>
                        </tr>
                    </thead>
                    <tbody id="financeTableBody" class="divide-y divide-slate-100"></tbody>
                </table>
            </div>
        </div>
    </main>

    <!-- Modal Add / Edit Customer -->
    <div id="customerModal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-xs hidden items-center justify-center p-4 z-50">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-2xl max-h-[90vh] overflow-y-auto">
            <h3 id="customerModalTitle" class="text-lg font-bold mb-4 text-slate-800">បន្ថែមព័ត៌មានភ្ញៀវ / ម៉ូយប្រចាំ</h3>
            <form onsubmit="saveCustomer(event)" class="space-y-3 text-sm">
                <input type="hidden" id="editCustId" value="">
                <div>
                    <label class="block font-medium mb-1">ឈ្មោះភ្ញៀវ ឬ ហាង *</label>
                    <input type="text" id="custName" required placeholder="ឧ. បងវុទ្ធី" class="w-full border border-slate-300 rounded-xl p-2.5">
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block font-medium mb-1">ប្រភេទភ្ញៀវ</label>
                        <select id="custType" class="w-full border border-slate-300 rounded-xl p-2.5 bg-white">
                            <option value="ម៉ូយប្រចាំ">ម៉ូយប្រចាំ</option>
                            <option value="តំណាងចែកចាយខេត្ត">តំណាងចែកចាយខេត្ត</option>
                            <option value="ភ្ញៀវរាយ">ភ្ញៀវរាយ</option>
                        </select>
                    </div>
                    <div>
                        <label class="block font-medium mb-1">លេខទូរស័ព្ទ *</label>
                        <input type="text" id="custPhone" required placeholder="068730333" class="w-full border border-slate-300 rounded-xl p-2.5">
                    </div>
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block font-medium mb-1">Telegram Username</label>
                        <input type="text" id="custTelegram" placeholder="@username" class="w-full border border-slate-300 rounded-xl p-2.5">
                    </div>
                    <div>
                        <label class="block font-medium mb-1">ខេត្ត / ទីតាំង</label>
                        <input type="text" id="custLocation" placeholder="បាត់ដំបង / ភ្នំពេញ" class="w-full border border-slate-300 rounded-xl p-2.5">
                    </div>
                </div>
                <div>
                    <label class="block font-medium mb-1">ដឹកជញ្ជូនតាម (Combo Box)</label>
                    <select id="custDeliverySelect" onchange="toggleCustomDelivery()" class="w-full border border-slate-300 rounded-xl p-2.5 bg-white">
                        <option value="វិរៈប៊ុនថាំ">វិរៈប៊ុនថាំ</option>
                        <option value="តាក់ស៊ី">តាក់ស៊ី</option>
                        <option value="ដឹកផ្ទាល់">ដឹកផ្ទាល់</option>
                        <option value="ផ្សេងៗ">ផ្សេងៗ</option>
                    </select>
                    <input type="text" id="custDeliveryCustom" placeholder="បញ្ជាក់មធ្យោបាយដឹកជញ្ជូនផ្សេងៗ..." class="w-full border border-slate-300 rounded-xl p-2.5 mt-2 hidden">
                </div>
                <div class="bg-blue-50 p-3 rounded-xl border border-blue-200">
                    <label class="block font-bold text-blue-900 mb-1">🎯 កំណត់កូតា / បរិមាណកម្មង់ប្រចាំខែ (Quota)</label>
                    <div class="grid grid-cols-2 gap-2">
                        <div>
                            <label class="text-[11px] text-slate-600">បរិមាណកំណត់ (ឧ. 50)</label>
                            <input type="number" step="0.1" id="custQuotaQty" value="0" placeholder="0 = មិនកំណត់" class="w-full border border-slate-300 rounded-lg p-2 bg-white">
                        </div>
                        <div>
                            <label class="text-[11px] text-slate-600">ខ្នាត (kg / កេស / លីត្រ)</label>
                            <input type="text" id="custQuotaUnit" value="kg" placeholder="kg / កេស / ដង" class="w-full border border-slate-300 rounded-lg p-2 bg-white">
                        </div>
                    </div>
                </div>
                <div class="flex justify-end space-x-2 pt-2">
                    <button type="button" onclick="closeCustomerModal()" class="px-4 py-2 border border-slate-300 rounded-xl text-slate-600">បោះបង់</button>
                    <button type="submit" class="px-5 py-2 bg-emerald-600 text-white rounded-xl font-semibold">រក្សាទុក</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Modal Edit Customer Quota -->
    <div id="editQuotaModal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-xs hidden items-center justify-center p-4 z-50">
        <div class="bg-white rounded-2xl max-w-sm w-full p-6 shadow-2xl">
            <h3 class="text-lg font-bold mb-1">កែប្រែកូតាកម្មង់ប្រចាំខែ</h3>
            <p id="editQuotaCustName" class="text-xs text-slate-500 mb-4"></p>
            <form onsubmit="saveEditedQuota(event)" class="space-y-3 text-sm">
                <input type="hidden" id="editQuotaCustId">
                <div>
                    <label class="block font-medium mb-1">ចំនួន ឬ បរិមាណកំណត់ប្រចាំខែ</label>
                    <input type="number" step="0.1" id="editQuotaQtyInput" required class="w-full border border-slate-300 rounded-xl p-2.5">
                </div>
                <div>
                    <label class="block font-medium mb-1">ខ្នាត</label>
                    <input type="text" id="editQuotaUnitInput" required class="w-full border border-slate-300 rounded-xl p-2.5">
                </div>
                <div class="flex justify-end space-x-2 pt-3">
                    <button type="button" onclick="closeEditQuotaModal()" class="px-4 py-2 border border-slate-300 rounded-xl text-slate-600">បោះបង់</button>
                    <button type="submit" class="px-5 py-2 bg-blue-600 text-white rounded-xl font-semibold">រក្សាទុក</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Modal Add / Edit Sale -->
    <div id="saleModal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-xs hidden items-center justify-center p-4 z-50">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-2xl max-h-[90vh] overflow-y-auto">
            <h3 id="saleModalTitle" class="text-lg font-bold mb-4 text-slate-800">កត់ត្រាការលក់ថ្មី (Kfood 116)</h3>
            <form onsubmit="saveSale(event)" class="space-y-3 text-sm">
                <input type="hidden" id="editSaleId" value="">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <label class="block font-medium mb-1">ជ្រើសរើសអតិថិជន *</label>
                        <select id="saleCustomerId" onchange="onSaleCustomerChange()" required class="w-full border border-slate-300 rounded-xl p-2.5 bg-white"></select>
                    </div>
                    <div>
                        <label class="block font-medium mb-1">កាលបរិច្ឆេទលក់ *</label>
                        <input type="date" id="saleDate" required class="w-full border border-slate-300 rounded-xl p-2.5">
                    </div>
                </div>
                <div class="bg-slate-50 border border-slate-200 rounded-xl p-2.5 space-y-1.5">
                    <div class="flex flex-wrap justify-between items-center gap-1">
                        <label for="saleCustomerLocation" class="block text-xs font-semibold text-slate-700">📍 ទីតាំងដឹកជញ្ជូន / អាសយដ្ឋានភ្ញៀវ</label>
                        <label class="inline-flex items-center gap-1.5 text-[11px] text-blue-700 font-medium cursor-pointer select-none">
                            <input type="checkbox" id="updateCustomerDefaultLocation" class="w-3.5 h-3.5 accent-blue-600 rounded">
                            <span>រក្សាទុកជាទីតាំងដើមភ្ញៀវ</span>
                        </label>
                    </div>
                    <input type="text" id="saleCustomerLocation" placeholder="វាយបញ្ចូល ឬកែទីតាំងសម្រាប់វិក្កយបត្រនេះ..." class="w-full border border-slate-300 rounded-lg p-2 bg-white text-sm text-slate-800 focus:border-blue-500 focus:outline-none">
                </div>
                <div id="saleQuotaBanner" class="text-xs p-2 rounded-lg bg-blue-50 text-blue-800 hidden"></div>
                <div id="saleMergeUnpaidBox" class="hidden bg-amber-50 border border-amber-300 rounded-xl p-2.5 space-y-2 text-xs">
                    <label class="flex items-start gap-2 cursor-pointer select-none">
                        <input type="checkbox" id="saleAppendToUnpaidCheckbox" onchange="toggleSaleAppendTargetSelect()" class="mt-0.5 w-4 h-4 accent-amber-600 rounded">
                        <span class="font-bold text-amber-950">🔗 ភ្ញៀវនេះមានវិក្កយបត្រជំពាក់ — បញ្ចូលការកម្មង់ថ្មីនេះចូលទៅក្នុងវិក្កយបត្រនោះ (រក្សាថ្ងៃខែដាច់ពីគ្នា)</span>
                    </label>
                    <select id="saleAppendTargetSaleId" class="hidden w-full border border-amber-300 rounded-lg p-1.5 bg-white text-xs font-semibold text-slate-800"></select>
                </div>
                <div>
                    <div class="flex justify-between items-center mb-1">
                        <label class="block font-medium">មុខទំនិញក្នុងវិក្កយបត្រនេះ (Multi-Item Order)</label>
                        <button type="button" onclick="addSaleLineItemRow()" class="text-xs bg-indigo-600 hover:bg-indigo-700 text-white px-2.5 py-1 rounded-lg font-semibold">+ បន្ថែមមុខទំនិញ</button>
                    </div>
                    <div id="saleLineItemsContainer" class="space-y-2 bg-slate-50 border border-slate-200 rounded-xl p-2.5"></div>
                    <input type="hidden" id="saleItems" required>
                    <input type="hidden" id="saleQty" value="1">
                    <input type="hidden" id="saleProductSelect" value="">
                    <input type="hidden" id="saleUnitPriceKhr" value="0">
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block font-medium mb-1 text-slate-800">តម្លៃសរុប (៛) *</label>
                        <input type="number" step="100" id="saleAmountKhr" oninput="syncSaleUsdFromKhr()" required placeholder="0 ៛" class="w-full border-2 border-blue-400 rounded-xl p-2.5 font-bold text-blue-800 bg-blue-50/30">
                    </div>
                    <div>
                        <label class="block font-medium mb-1 text-slate-600">គិតជាដុល្លារ ($)</label>
                        <input type="number" step="0.01" id="saleAmountUsd" oninput="syncSaleKhrFromUsd()" placeholder="0.00" class="w-full border border-slate-300 rounded-xl p-2.5 font-bold text-slate-700">
                    </div>
                </div>

                <div class="bg-emerald-50/80 border border-emerald-300 rounded-xl p-3 space-y-2.5">
                    <div class="flex flex-wrap justify-between items-center gap-1">
                        <label class="text-xs font-bold text-emerald-950">💳 កន្លែងទូទាត់ប្រាក់ / បង់មុន (Deposit & Payment)</label>
                        <div class="flex flex-wrap gap-1">
                            <button type="button" onclick="setSaleDepositPercent(30)" class="text-[10px] bg-amber-500 hover:bg-amber-600 text-white px-2 py-0.5 rounded font-semibold">បង់មុន 30%</button>
                            <button type="button" onclick="setSaleDepositPercent(50)" class="text-[10px] bg-blue-600 hover:bg-blue-700 text-white px-2 py-0.5 rounded font-semibold">បង់មុន 50%</button>
                            <button type="button" onclick="setSaleFullPaid()" class="text-[10px] bg-emerald-600 hover:bg-emerald-700 text-white px-2 py-0.5 rounded font-semibold">បង់ផ្តាច់ 100%</button>
                            <button type="button" onclick="setSaleUnpaid()" class="text-[10px] bg-rose-600 hover:bg-rose-700 text-white px-2 py-0.5 rounded font-semibold">ជំពាក់ 0៛</button>
                        </div>
                    </div>
                    <div class="grid grid-cols-2 gap-2">
                        <div>
                            <label class="text-[11px] font-semibold text-emerald-900">ប្រាក់បង់មុន / បានបង់ (៛) *</label>
                            <input type="number" step="100" id="salePaidAmountKhr" oninput="updateSaleBalancePreview()" required value="0" class="w-full border-2 border-emerald-400 rounded-lg p-2 bg-white font-bold text-emerald-700">
                        </div>
                        <div>
                            <label class="text-[11px] font-semibold text-rose-800">ប្រាក់នៅជំពាក់សល់ (៛)</label>
                            <input type="text" id="saleBalanceDueDisplay" readonly value="0 ៛" class="w-full border border-slate-200 rounded-lg p-2 bg-slate-100 font-bold text-rose-600">
                        </div>
                    </div>
                    <div class="grid grid-cols-2 gap-2">
                        <div>
                            <label class="text-[11px] text-slate-600">វិធីទូទាត់ប្រាក់</label>
                            <select id="salePaymentMethod" class="w-full border border-emerald-200 rounded-lg p-1.5 bg-white text-xs font-semibold text-slate-800">
                                <option value="សាច់ប្រាក់ (Cash)">💵 សាច់ប្រាក់ (Cash)</option>
                                <option value="ABA / KHQR">📱 ABA / KHQR</option>
                                <option value="ACLEDA / KHQR">🏦 ACLEDA / KHQR</option>
                                <option value="Wing / TrueMoney">📲 Wing / TrueMoney</option>
                                <option value="ផ្ទេរប្រាក់ផ្សេងៗ">💳 ផ្ទេរប្រាក់ផ្សេងៗ</option>
                            </select>
                        </div>
                        <div>
                            <label class="text-[11px] text-slate-600">បង់ប្រាក់បន្ថែមលើកក្រោយ (+៛)</label>
                            <div class="flex gap-1">
                                <input type="number" step="100" id="saleExtraInstallmentKhr" placeholder="ឧ. 50000" class="w-full border border-blue-200 rounded-lg p-1.5 bg-white text-xs font-bold text-blue-800">
                                <button type="button" onclick="applyExtraInstallmentPayment()" class="bg-blue-600 hover:bg-blue-700 text-white text-[11px] px-2.5 rounded-lg font-bold whitespace-nowrap">+ បូកបង់</button>
                            </div>
                        </div>
                    </div>
                    <div>
                        <label class="text-[11px] text-slate-600">កំណត់ចំណាំការបង់មុន / ទូទាត់ (ឧ. ថ្ងៃកក់ប្រាក់)</label>
                        <input type="text" id="salePaymentNote" placeholder="ឧ. កក់មុនថ្ងៃទី 07/12 តាម ABA..." class="w-full border border-emerald-200 rounded-lg p-1.5 bg-white text-xs">
                    </div>
                </div>

                <div>
                    <label class="block font-medium mb-1">ស្ថានភាពដឹកជញ្ជូន</label>
                    <select id="saleDelivery" class="w-full border border-slate-300 rounded-xl p-2.5 bg-white">
                        <option value="កំពុងរៀបចំ">កំពុងរៀបចំ</option>
                        <option value="ផ្ញើរួចរាល់">ផ្ញើរួចរាល់</option>
                    </select>
                </div>
                <div class="flex justify-end space-x-2 pt-3">
                    <button type="button" onclick="closeSaleModal()" class="px-4 py-2 border border-slate-300 rounded-xl text-slate-600">បោះបង់</button>
                    <button type="submit" id="btnSaveSaleSubmit" class="px-5 py-2 bg-blue-600 text-white rounded-xl font-semibold">រក្សាទុកការលក់</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Modal Add / Edit Product -->
    <div id="productModal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-xs hidden items-center justify-center p-4 z-50">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-2xl max-h-[90vh] overflow-y-auto">
            <h3 id="productModalTitle" class="text-lg font-bold mb-4 text-slate-800">បន្ថែមមុខទំនិញចូលស្តុក</h3>
            <form onsubmit="saveProduct(event)" class="space-y-3 text-sm">
                <input type="hidden" id="editProdId" value="">
                <div>
                    <label class="block font-medium mb-1">ឈ្មោះទំនិញ *</label>
                    <input type="text" id="prodName" oninput="updateSplitStockVisibilityForProductName()" required placeholder="ឧ. ទាកក 1.1kg ឬ ម្សៅបំពងស្រួយ" class="w-full border border-slate-300 rounded-xl p-2.5">
                </div>
                <div id="prodSplitStockSection" class="hidden bg-slate-50 border border-slate-200 rounded-xl p-3 space-y-2.5">
                    <label class="block font-bold text-slate-800">ប្រភេទ និងចំនួនស្តុកបំបែកតាមប្រភេទ</label>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                        <div class="bg-white border border-indigo-200 rounded-xl p-2.5 space-y-1.5">
                            <label class="flex items-center gap-2 cursor-pointer select-none">
                                <input type="checkbox" id="prodTypeMarinate" value="ទឹកប្រឡាក់" onchange="toggleSplitStockInputs(); syncTotalStockFromSplit();" class="prod-type-checkbox w-4 h-4 accent-indigo-600 rounded">
                                <span class="font-bold text-indigo-900">🥣 ទឹកប្រឡាក់</span>
                            </label>
                            <div>
                                <label class="text-[11px] text-slate-500 block">ចំនួនស្តុក ទឹកប្រឡាក់</label>
                                <input type="number" step="0.1" id="prodStockMarinate" value="0" oninput="syncTotalStockFromSplit()" class="w-full border border-indigo-200 rounded-lg p-1.5 text-xs font-bold text-indigo-800 bg-indigo-50/30">
                            </div>
                        </div>
                        <div class="bg-white border border-amber-200 rounded-xl p-2.5 space-y-1.5">
                            <label class="flex items-center gap-2 cursor-pointer select-none">
                                <input type="checkbox" id="prodTypeGlaze" value="ទឹកលាប" onchange="toggleSplitStockInputs(); syncTotalStockFromSplit();" class="prod-type-checkbox w-4 h-4 accent-amber-600 rounded">
                                <span class="font-bold text-amber-900">🍯 ទឹកលាប</span>
                            </label>
                            <div>
                                <label class="text-[11px] text-slate-500 block">ចំនួនស្តុក ទឹកលាប</label>
                                <input type="number" step="0.1" id="prodStockGlaze" value="0" oninput="syncTotalStockFromSplit()" class="w-full border border-amber-200 rounded-lg p-1.5 text-xs font-bold text-amber-800 bg-amber-50/30">
                            </div>
                        </div>
                    </div>
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block font-medium mb-1">ខ្នាត *</label>
                        <input type="text" id="prodUnit" required placeholder="ក្បាល / kg / លីត្រ" class="w-full border border-slate-300 rounded-xl p-2.5">
                    </div>
                    <div>
                        <label class="block font-medium mb-1">ចំនួនស្តុក *</label>
                        <input type="number" step="0.1" id="prodStock" required value="0" class="w-full border border-slate-300 rounded-xl p-2.5">
                    </div>
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block font-medium mb-1 text-slate-700">លេខ Lot / Batch ផលិត</label>
                        <input type="text" id="prodBatch" placeholder="ឧ. LOT-2026-12A" class="w-full border border-slate-300 rounded-xl p-2.5">
                    </div>
                    <div>
                        <label class="block font-medium mb-1 text-slate-700">ថ្ងៃផុតកំណត់ (EXP)</label>
                        <input type="date" id="prodExpiry" class="w-full border border-slate-300 rounded-xl p-2.5">
                    </div>
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                    <div>
                        <label class="block font-medium mb-1 text-amber-800">តម្លៃដើម (៛) *</label>
                        <input type="number" step="100" id="prodCostKhr" oninput="previewProdUsd()" required placeholder="14000" class="w-full border-2 border-amber-400 rounded-xl p-2.5 font-bold text-amber-800">
                        <p id="prodCostUsdHint" class="text-[11px] text-slate-500 mt-0.5">≈ $0.00</p>
                    </div>
                    <div>
                        <label class="block font-medium mb-1 text-emerald-800">តម្លៃម៉ូយ (៛) *</label>
                        <input type="number" step="100" id="prodWholesaleKhr" oninput="previewProdUsd()" required placeholder="18000" class="w-full border-2 border-emerald-400 rounded-xl p-2.5 font-bold text-emerald-700">
                        <p id="prodWholesaleUsdHint" class="text-[11px] text-slate-500 mt-0.5">≈ $0.00</p>
                    </div>
                    <div>
                        <label class="block font-medium mb-1 text-blue-800">តម្លៃរាយ (៛) *</label>
                        <input type="number" step="100" id="prodRetailKhr" oninput="previewProdUsd()" required placeholder="22000" class="w-full border-2 border-blue-300 rounded-xl p-2.5 font-bold text-blue-700">
                        <p id="prodRetailUsdHint" class="text-[11px] text-slate-500 mt-0.5">≈ $0.00</p>
                    </div>
                </div>
                <div class="flex justify-end space-x-2 pt-3">
                    <button type="button" onclick="closeProductModal()" class="px-4 py-2 border border-slate-300 rounded-xl text-slate-600">បោះបង់</button>
                    <button type="submit" class="px-5 py-2 bg-indigo-600 text-white rounded-xl font-semibold">រក្សាទុក</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Modal Stock Closing -->
    <div id="closeStockModal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-xs hidden items-center justify-center p-4 z-50">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-2xl">
            <h3 class="text-lg font-bold mb-1">📋 បិទស្តុកទំនិញ (Stock Closing)</h3>
            <p class="text-xs text-slate-500 mb-4">ផ្ទៀងផ្ទាត់ស្តុកក្នុងប្រព័ន្ធ និងស្តុករាប់ជាក់ស្តែង</p>
            <form onsubmit="submitStockClosing(event)" class="space-y-3 text-sm">
                <div>
                    <label class="block font-medium mb-1">ជ្រើសរើសមុខទំនិញ *</label>
                    <select id="closeStockProdId" onchange="updateSystemStockPreview()" required class="w-full border border-slate-300 rounded-xl p-2.5 bg-white"></select>
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block font-medium mb-1">ស្តុកក្នុងប្រព័ន្ធ</label>
                        <input type="number" step="0.1" id="closeSystemQty" readonly class="w-full border border-slate-300 rounded-xl p-2.5 bg-slate-100 font-bold">
                    </div>
                    <div>
                        <label class="block font-medium mb-1">ស្តុករាប់ជាក់ស្តែង *</label>
                        <input type="number" step="0.1" id="closeActualQty" required class="w-full border-2 border-amber-400 rounded-xl p-2.5">
                    </div>
                </div>
                <div>
                    <label class="block font-medium mb-1">កំណត់ចំណាំ / មូលហេតុលម្អៀង</label>
                    <input type="text" id="closeStockNote" placeholder="ឧ. បិទស្តុកប្រចាំខែធ្នូ / ខូចខាត..." class="w-full border border-slate-300 rounded-xl p-2.5">
                </div>
                <div class="flex justify-end space-x-2 pt-3">
                    <button type="button" onclick="closeStockModalBox()" class="px-4 py-2 border border-slate-300 rounded-xl text-slate-600">បោះបង់</button>
                    <button type="submit" class="px-5 py-2 bg-amber-600 text-white rounded-xl font-semibold">បញ្ជាក់បិទស្តុក</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Modal Add Expense / Other Income -->
    <div id="expenseModal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-xs hidden items-center justify-center p-4 z-50">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-2xl">
            <h3 class="text-lg font-bold mb-4">កត់ត្រាចំណាយ ឬ ចំណូលផ្សេងៗ</h3>
            <form onsubmit="saveFinanceRecord(event)" class="space-y-3 text-sm">
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block font-medium mb-1">ប្រភេទប្រតិបត្តិការ</label>
                        <select id="finType" class="w-full border border-slate-300 rounded-xl p-2.5 bg-white">
                            <option value="ចំណាយ">ចំណាយ (-)</option>
                            <option value="ចំណូលផ្សេងៗ">ចំណូលផ្សេងៗ (+)</option>
                        </select>
                    </div>
                    <div>
                        <label class="block font-medium mb-1">កាលបរិច្ឆេទ *</label>
                        <input type="date" id="finDate" required class="w-full border border-slate-300 rounded-xl p-2.5">
                    </div>
                </div>
                <div>
                    <label class="block font-medium mb-1">ផ្នែក / ប្រភេទ</label>
                    <select id="finCategory" class="w-full border border-slate-300 rounded-xl p-2.5 bg-white">
                        <option value="ទិញវត្ថុធាតុដើម / ស្តុក">ទិញវត្ថុធាតុដើម / ស្តុក</option>
                        <option value="ថ្លៃដឹកជញ្ជូន / ផ្ញើឥវ៉ាន់">ថ្លៃដឹកជញ្ជូន / ផ្ញើឥវ៉ាន់</option>
                        <option value="សម្ភារៈវេចខ្ចប់ (ថង់/ឡាបែល)">សម្ភារៈវេចខ្ចប់ (ថង់/ឡាបែល)</option>
                        <option value="ប្រាក់ខែបុគ្គលិក / ឈ្នួល">ប្រាក់ខែបុគ្គលិក / ឈ្នួល</option>
                        <option value="ទឹក / ភ្លើង / ទីតាំង">ទឹក / ភ្លើង / ទីតាំង</option>
                        <option value="ផ្សេងៗ">ផ្សេងៗ</option>
                    </select>
                </div>
                <div>
                    <label class="block font-medium mb-1">បរិយាយលម្អិត *</label>
                    <input type="text" id="finDesc" required placeholder="ឧ. ទិញគ្រឿងទេស និងសម្ភារៈវេចខ្ចប់" class="w-full border border-slate-300 rounded-xl p-2.5">
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block font-medium mb-1 text-emerald-800">ទឹកប្រាក់ (៛) *</label>
                        <input type="number" step="100" id="finAmountKhr" oninput="syncFinUsdFromKhr()" required placeholder="0 ៛" class="w-full border-2 border-emerald-400 rounded-xl p-2.5 font-bold text-emerald-700 bg-emerald-50/40">
                    </div>
                    <div>
                        <label class="block font-medium mb-1 text-slate-600">គិតជាដុល្លារ ($)</label>
                        <input type="number" step="0.01" id="finAmountUsd" oninput="syncFinKhrFromUsd()" placeholder="0.00" class="w-full border border-slate-300 rounded-xl p-2.5 font-bold text-blue-700">
                    </div>
                </div>
                <div class="flex justify-end space-x-2 pt-3">
                    <button type="button" onclick="closeExpenseModal()" class="px-4 py-2 border border-slate-300 rounded-xl text-slate-600">បោះបង់</button>
                    <button type="submit" class="px-5 py-2 bg-rose-600 text-white rounded-xl font-semibold">រក្សាទុក</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Modal Settings -->
    <div id="settingsModal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-xs hidden items-center justify-center p-4 z-50">
        <div class="bg-white rounded-2xl max-w-lg w-full p-6 shadow-2xl max-h-[90vh] overflow-y-auto">
            <div class="flex justify-between items-center mb-4">
                <h3 class="text-lg font-bold text-slate-800">⚙️ ការកំណត់ស្តង់ដារហាង & Cloud Sync</h3>
                <button type="button" onclick="closeSettingsModal()" class="text-slate-400 hover:text-slate-700 text-xl font-bold px-2">✕</button>
            </div>

            <div class="space-y-5 text-sm">
                <div class="bg-slate-50 border border-slate-200 rounded-xl p-4 space-y-3">
                    <h4 class="font-bold text-slate-800">🏪 ព័ត៌មានហាង និង KHQR សម្រាប់ដាក់លើវិក្កយបត្រ</h4>
                    <div>
                        <label class="block text-xs font-medium text-slate-600 mb-1">លេខទូរស័ព្ទ / អាសយដ្ឋានហាង (បង្ហាញលើវិក្កយបត្រ PDF)</label>
                        <input type="text" id="shopContactInput" placeholder="ឧ. 012 345 678 | ក្រុងបាត់ដំបង" class="w-full border border-slate-300 rounded-xl p-2 bg-white text-xs">
                    </div>
                    <div>
                        <label class="block text-xs font-medium text-slate-600 mb-1">រូបភាព KHQR Code ទូទាត់ប្រាក់ (ACLEDA / ABA)</label>
                        <div class="flex items-center gap-3">
                            <div id="khqrPreviewBox" class="w-20 h-20 rounded-xl border border-dashed border-slate-300 bg-white flex items-center justify-center text-[10px] text-slate-400 overflow-hidden">មិនទាន់មាន</div>
                            <div class="space-y-1.5">
                                <label class="inline-block bg-blue-600 hover:bg-blue-700 text-white text-xs px-3 py-1.5 rounded-lg cursor-pointer font-semibold">
                                    📷 Upload រូប KHQR
                                    <input type="file" accept="image/*" class="hidden" onchange="uploadKhqrImage(event)">
                                </label>
                                <button type="button" onclick="removeKhqrImage()" class="block text-xs text-rose-600 hover:underline">លុបរូប KHQR</button>
                            </div>
                        </div>
                    </div>
                    <div>
                        <label class="block text-xs font-medium text-slate-600 mb-1">🎨 ប្តូរ Icon / Logo កម្មវិធី (App Icon & Invoice Logo)</label>
                        <div class="flex items-center gap-3">
                            <button type="button" onclick="document.getElementById('logoInput').click()" class="bg-amber-400 hover:bg-amber-300 text-slate-950 text-xs px-3 py-1.5 rounded-lg font-bold shadow-2xs">
                                🖼️ ជ្រើសរើសរូប Icon ថ្មី
                            </button>
                            <button type="button" onclick="resetCustomLogo()" class="text-xs text-slate-500 hover:text-rose-600 underline">ត្រឡប់ទៅ Icon ដើម</button>
                        </div>
                    </div>
                    <button type="button" onclick="saveShopSettings()" class="bg-slate-800 hover:bg-slate-900 text-white text-xs px-4 py-2 rounded-xl font-semibold">រក្សាទុកព័ត៌មានហាង</button>
                </div>

                <div class="bg-blue-50/70 border border-blue-200 rounded-xl p-4 space-y-3">
                    <div class="flex justify-between items-center">
                        <h4 class="font-bold text-blue-950">☁️ ភ្ជាប់ Cloud Database (Supabase Sync)</h4>
                        <span id="cloudStatusBadge" class="text-[10px] px-2 py-0.5 rounded-full bg-slate-200 text-slate-700 font-semibold">Offline Local</span>
                    </div>
                    <p class="text-xs text-blue-800 leading-relaxed">
                        បញ្ចូល <b>Supabase URL</b> និង <b>Anon Key</b> (តារាងឈ្មោះ <code class="bg-white px-1 rounded">kfood_backups</code>) ដើម្បីរក្សាទុក និងទាញទិន្នន័យរវាងទូរស័ព្ទ និងកុំព្យូទ័រ។
                    </p>
                    <div>
                        <label class="block text-xs font-medium text-slate-700 mb-1">Supabase Project URL</label>
                        <input type="url" id="supabaseUrlInput" placeholder="https://xyzcompany.supabase.co" class="w-full border border-slate-300 rounded-xl p-2 bg-white text-xs">
                    </div>
                    <div>
                        <label class="block text-xs font-medium text-slate-700 mb-1">Supabase Anon Public Key</label>
                        <input type="password" id="supabaseKeyInput" placeholder="eyJhbGciOiJIUzI1NiIsInR5cCI6..." class="w-full border border-slate-300 rounded-xl p-2 bg-white text-xs">
                    </div>
                    <div class="flex flex-wrap gap-2 pt-1">
                        <button type="button" onclick="saveCloudConfig()" class="bg-blue-700 hover:bg-blue-800 text-white text-xs px-3 py-2 rounded-xl font-semibold">រក្សាទុកការភ្ជាប់</button>
                        <button type="button" onclick="pushToCloud()" class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs px-3 py-2 rounded-xl font-semibold">⬆️ បញ្ជូនឡើង Cloud</button>
                        <button type="button" onclick="pullFromCloud()" class="bg-indigo-600 hover:bg-indigo-700 text-white text-xs px-3 py-2 rounded-xl font-semibold">⬇️ ទាញពី Cloud</button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Modal Delete Confirmation -->
    <div id="deleteConfirmModal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-xs hidden items-center justify-center p-4 z-50">
        <div class="bg-white rounded-2xl max-w-sm w-full p-6 shadow-2xl text-center">
            <div class="w-12 h-12 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center mx-auto mb-3 text-2xl font-bold">!</div>
            <h3 class="text-lg font-bold text-slate-800 mb-1">បញ្ជាក់ការលុបទិន្នន័យ</h3>
            <p id="deleteConfirmMessage" class="text-sm text-slate-600 mb-5">តើអ្នកពិតជាចង់លុបទិន្នន័យនេះមែនទេ?</p>
            <div class="flex gap-2.5 justify-center">
                <button type="button" onclick="closeDeleteModal()" class="flex-1 px-4 py-2.5 border border-slate-300 rounded-xl text-slate-700 font-semibold text-sm hover:bg-slate-50">បោះបង់</button>
                <button type="button" id="btnConfirmDelete" class="flex-1 px-4 py-2.5 bg-rose-600 hover:bg-rose-700 text-white rounded-xl font-semibold text-sm shadow">យល់ព្រមលុប</button>
            </div>
        </div>
    </div>


    <!-- Modal Merge Unpaid Invoices for Same Customer -->
    <div id="mergeInvoicesModal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-xs hidden items-center justify-center p-4 z-50">
        <div class="bg-white rounded-2xl max-w-lg w-full p-6 shadow-2xl max-h-[90vh] overflow-y-auto">
            <div class="flex justify-between items-center mb-2">
                <h3 class="text-base md:text-lg font-bold text-slate-800">🔗 បញ្ចូលវិក្កយបត្រភ្ញៀវជំពាក់ជាវិក្កយបត្រតែមួយ</h3>
                <button type="button" onclick="closeMergeInvoicesModal()" class="text-slate-400 hover:text-slate-700 text-xl font-bold px-2">✕</button>
            </div>
            <p id="mergeCustSubtitle" class="text-xs text-slate-500 mb-3">រក្សាទុកកាលបរិច្ឆេទវិក្កយបត្រនីមួយៗដាច់ដោយឡែកក្នុងវិក្កយបត្ររួមតែមួយ</p>

            <div class="mb-3">
                <label class="block text-xs font-bold text-slate-700 mb-1">ជ្រើសរើសអតិថិជនដែលមានវិក្កយបត្រជំពាក់</label>
                <select id="mergeCustomerSelect" onchange="populateMergeCandidateList()" class="w-full border border-slate-300 rounded-xl p-2.5 text-sm bg-white"></select>
            </div>

            <div id="mergeCandidateList" class="space-y-2 mb-4 max-h-60 overflow-y-auto"></div>

            <div class="bg-slate-50 border border-slate-200 rounded-xl p-3 text-xs space-y-1 mb-4">
                <div class="flex justify-between">
                    <span class="text-slate-600">សរុបទឹកប្រាក់រួម (Total):</span>
                    <span id="mergePreviewTotal" class="font-bold text-slate-900">0 ៛</span>
                </div>
                <div class="flex justify-between">
                    <span class="text-emerald-700">បានបង់រួចរួម (Paid):</span>
                    <span id="mergePreviewPaid" class="font-bold text-emerald-700">0 ៛</span>
                </div>
                <div class="flex justify-between border-t border-slate-200 pt-1 text-sm">
                    <span class="font-bold text-rose-700">នៅជំពាក់សរុប (Balance):</span>
                    <span id="mergePreviewBalance" class="font-extrabold text-rose-600">0 ៛</span>
                </div>
            </div>

            <div class="flex justify-end gap-2">
                <button type="button" onclick="closeMergeInvoicesModal()" class="px-4 py-2 border border-slate-300 rounded-xl text-slate-600 text-sm">បោះបង់</button>
                <button type="button" onclick="confirmMergeSelectedInvoices()" class="px-5 py-2 bg-indigo-600 hover:bg-indigo-700 text-white rounded-xl font-semibold text-sm shadow">បញ្ចូលជាវិក្កយបត្រតែមួយ</button>
            </div>
        </div>
    </div>

    <!-- Modal Quick Deposit / Payment -->
    <div id="quickPaymentModal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-xs hidden items-center justify-center p-4 z-50">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-2xl">
            <div class="flex justify-between items-center mb-3">
                <h3 class="text-lg font-bold text-slate-800">💳 កត់ត្រាទូទាត់ប្រាក់ / បង់មុន</h3>
                <button type="button" onclick="closeQuickPaymentModal()" class="text-slate-400 hover:text-slate-700 text-xl font-bold px-2">✕</button>
            </div>
            <div class="bg-slate-50 border border-slate-200 rounded-xl p-3 text-xs space-y-1 mb-4">
                <p class="font-bold text-slate-800 text-sm" id="qpCustName">-</p>
                <p class="text-slate-500" id="qpInvInfo">-</p>
                <div class="grid grid-cols-3 gap-2 pt-2 border-t border-slate-200 mt-2">
                    <div>
                        <span class="text-[10px] text-slate-500 block">សរុបវិក្កយបត្រ</span>
                        <span id="qpTotalKhr" class="font-bold text-slate-800">0 ៛</span>
                    </div>
                    <div>
                        <span class="text-[10px] text-emerald-700 block">បានបង់រួច</span>
                        <span id="qpPaidKhr" class="font-bold text-emerald-700">0 ៛</span>
                    </div>
                    <div>
                        <span class="text-[10px] text-rose-700 block">នៅជំពាក់សល់</span>
                        <span id="qpBalanceKhr" class="font-extrabold text-rose-600">0 ៛</span>
                    </div>
                </div>
            </div>
            <form onsubmit="submitQuickPayment(event)" class="space-y-3 text-sm">
                <input type="hidden" id="qpSaleId">
                <div>
                    <div class="flex justify-between items-center mb-1">
                        <label class="font-bold text-emerald-900">ចំនួនទឹកប្រាក់ទូទាត់ / បង់មុនលើកនេះ (៛) *</label>
                        <button type="button" onclick="fillQuickPaymentRemaining()" class="text-[11px] bg-emerald-600 text-white px-2 py-0.5 rounded font-semibold">បង់ផ្តាច់នៅសល់</button>
                    </div>
                    <input type="number" step="100" min="0" id="qpAddAmountKhr" required placeholder="បញ្ចូលទឹកប្រាក់បង់..." class="w-full border-2 border-emerald-400 rounded-xl p-2.5 font-bold text-emerald-800 text-base">
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block font-medium text-xs mb-1">វិធីទូទាត់ប្រាក់</label>
                        <select id="qpMethod" class="w-full border border-slate-300 rounded-xl p-2 text-xs bg-white font-semibold">
                            <option value="សាច់ប្រាក់ (Cash)">💵 សាច់ប្រាក់ (Cash)</option>
                            <option value="ABA / KHQR">📱 ABA / KHQR</option>
                            <option value="ACLEDA / KHQR">🏦 ACLEDA / KHQR</option>
                            <option value="Wing / TrueMoney">📲 Wing / TrueMoney</option>
                            <option value="ផ្ទេរប្រាក់ផ្សេងៗ">💳 ផ្ទេរប្រាក់ផ្សេងៗ</option>
                        </select>
                    </div>
                    <div>
                        <label class="block font-medium text-xs mb-1">កាលបរិច្ឆេទទូទាត់</label>
                        <input type="date" id="qpDate" required class="w-full border border-slate-300 rounded-xl p-2 text-xs">
                    </div>
                </div>
                <div>
                    <label class="block font-medium text-xs mb-1">កំណត់ចំណាំ (ឧ. កក់មុន / បង់ផ្តាច់)</label>
                    <input type="text" id="qpNote" placeholder="ឧ. បង់មុន 50,000៛ តាម ABA" class="w-full border border-slate-300 rounded-xl p-2 text-xs">
                </div>
                <div class="flex justify-end gap-2 pt-2">
                    <button type="button" onclick="closeQuickPaymentModal()" class="px-4 py-2 border border-slate-300 rounded-xl text-slate-600">បោះបង់</button>
                    <button type="submit" class="px-5 py-2 bg-emerald-600 hover:bg-emerald-700 text-white rounded-xl font-bold shadow">✅ រក្សាទុកការទូទាត់</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Modal Invoice Card -->
    <div id="invoiceModal" class="fixed inset-0 bg-slate-900/70 backdrop-blur-xs hidden items-center justify-center p-4 z-50">
        <div class="bg-white rounded-2xl max-w-md w-full p-5 shadow-2xl max-h-[92vh] overflow-y-auto">
            <div class="flex justify-between items-center mb-3">
                <h3 class="text-base font-bold text-slate-800">🧾 វិក្កយបត្រស្តង់ដារ (Invoice)</h3>
                <div class="flex items-center gap-1.5">
                    <button type="button" onclick="window.print()" class="bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs px-2.5 py-1.5 rounded-lg font-semibold">🖨️ Print / PDF</button>
                    <button type="button" onclick="closeInvoiceModal()" class="text-slate-400 hover:text-slate-700 text-xl font-bold px-2">✕</button>
                </div>
            </div>

            <div id="printableInvoiceArea" class="bg-white border-2 border-slate-200 rounded-2xl p-4 mb-3 shadow-xs">
                <div class="flex justify-between items-start border-b border-slate-200 pb-3 mb-3">
                    <div class="flex items-center gap-2.5">
                        <div id="invLogoSlot" class="w-10 h-10 rounded-xl bg-blue-900 text-white flex flex-col items-center justify-center font-extrabold text-xs overflow-hidden">
                            <span>Kfood</span><span class="text-amber-400">116</span>
                        </div>
                        <div>
                            <h4 class="font-bold text-base text-slate-900 leading-tight">Kfood 116</h4>
                            <p id="invShopContact" class="text-[11px] text-slate-500">ប្រព័ន្ធចែកចាយផលិតផលម្ហូបអាហារ</p>
                        </div>
                    </div>
                    <div class="text-right">
                        <span class="text-[10px] uppercase tracking-wider font-bold text-blue-700 bg-blue-50 px-2 py-0.5 rounded">INVOICE</span>
                        <p id="invCardCode" class="text-xs font-bold text-slate-800 mt-1">INV-000000</p>
                        <p id="invCardDate" class="text-[11px] text-slate-500">2026-12-05</p>
                    </div>
                </div>

                <div class="grid grid-cols-2 gap-2 text-xs mb-3 bg-slate-50 p-2.5 rounded-xl">
                    <div>
                        <p class="text-[10px] text-slate-400 uppercase font-semibold">អតិថិជន (Bill To)</p>
                        <p id="invCardCustName" class="font-bold text-slate-800 mt-0.5">-</p>
                        <p id="invCardCustPhone" class="text-slate-600">-</p>
                        <p id="invCardCustLocation" class="text-[11px] text-slate-700 font-medium mt-0.5">📍 -</p>
                    </div>
                    <div class="text-right">
                        <p class="text-[10px] text-slate-400 uppercase font-semibold">ដឹកជញ្ជូន (Delivery)</p>
                        <p id="invCardDelivery" class="font-semibold text-slate-800 mt-0.5">-</p>
                        <p id="invCardStatusBadge" class="inline-block text-[10px] font-bold px-2 py-0.5 rounded-full mt-0.5">-</p>
                    </div>
                </div>

                <table class="w-full text-xs mb-3 border-collapse">
                    <thead>
                        <tr class="border-b border-slate-200 text-slate-500">
                            <th class="py-1.5 text-left">មុខទំនិញ</th>
                            <th class="py-1.5 text-center">ចំនួន</th>
                            <th class="py-1.5 text-right">សរុប</th>
                        </tr>
                    </thead>
                    <tbody id="invCardItemsTbody">
                        <tr class="border-b border-slate-100">
                            <td id="invCardItemName" class="py-2 font-semibold text-slate-800">-</td>
                            <td id="invCardItemQty" class="py-2 text-center text-slate-700">-</td>
                            <td id="invCardItemTotal" class="py-2 text-right font-bold text-slate-900">-</td>
                        </tr>
                    </tbody>
                </table>

                <div class="flex justify-between items-end gap-3 pt-1">
                    <div id="invKhqrContainer" class="hidden text-center">
                        <img id="invKhqrImg" src="" alt="KHQR" class="w-20 h-20 object-contain border rounded-lg p-1 bg-white">
                        <span class="block text-[9px] text-slate-500 font-semibold mt-0.5">ស្កេនបង់ប្រាក់ KHQR</span>
                    </div>
                    <div class="flex-1 text-right space-y-1 text-xs">
                        <div class="flex justify-between text-slate-600">
                            <span>សរុបទឹកប្រាក់ (Total):</span>
                            <span id="invCardGrandTotal" class="font-bold text-slate-900">0 ៛</span>
                        </div>
                        <div class="flex justify-between text-emerald-700">
                            <span>បានបង់រួច (Paid):</span>
                            <span id="invCardPaidAmt" class="font-bold">0 ៛</span>
                        </div>
                        <div class="flex justify-between text-rose-600 border-t border-slate-200 pt-1 text-sm">
                            <span class="font-bold">នៅជំពាក់សល់ (Balance):</span>
                            <span id="invCardBalanceAmt" class="font-extrabold">0 ៛</span>
                        </div>
                        <p id="invCardUsdEquiv" class="text-[11px] text-slate-400">≈ $0.00</p>
                    </div>
                </div>
            </div>

            <details class="mb-3 text-xs">
                <summary class="cursor-pointer text-slate-500 hover:text-slate-800 font-medium">មើល/កែអត្ថបទសម្រាប់ផ្ញើសារ Telegram</summary>
                <textarea id="invoicePreviewTextarea" rows="7" class="w-full mt-2 border border-slate-200 rounded-xl p-2.5 bg-slate-50 font-sans text-xs text-slate-800 focus:outline-none"></textarea>
            </details>

            <div class="space-y-2">
                <button type="button" onclick="copyCurrentInvoice()" id="btnCopyInv" class="w-full bg-slate-800 hover:bg-slate-900 text-white py-2.5 rounded-xl font-semibold text-sm flex items-center justify-center gap-2 transition">
                    <span>📋 ចម្លងវិក្កយបត្រ (Copy Text)</span>
                </button>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                    <a id="btnSendTelegram" href="#" target="_blank" rel="noopener noreferrer" onclick="handleTelegramClick(event)" class="w-full bg-sky-500 hover:bg-sky-600 text-white py-2.5 px-3 rounded-xl font-semibold text-xs sm:text-sm flex items-center justify-center gap-2 transition shadow">
                        <svg class="w-4 h-4 fill-current shrink-0" viewBox="0 0 24 24"><path d="M11.944 0A12 12 0 0 0 0 12a12 12 0 0 0 12 12 12 12 0 0 0 12-12A12 12 0 0 0 12 0a12 12 0 0 0-.056 0zm4.962 7.224c.1-.002.321.023.465.14a.506.506 0 0 1 .171.325c.016.093.036.306.02.472-.18 1.898-.962 6.502-1.36 8.627-.168.9-.499 1.201-.82 1.23-.696.065-1.225-.46-1.9-.902-1.056-.693-1.653-1.124-2.678-1.8-1.185-.78-.417-1.21.258-1.91.177-.184 3.247-2.977 3.307-3.23.007-.032.014-.15-.056-.212s-.174-.041-.249-.024c-.106.024-1.793 1.14-5.061 3.345-.48.33-.913.49-1.302.48-.428-.008-1.252-.241-1.865-.44-.752-.245-1.349-.374-1.297-.789.027-.216.325-.437.893-.663 3.498-1.524 5.83-2.529 6.998-3.014 3.332-1.386 4.025-1.627 4.476-1.635z"/></svg>
                        <span>ផ្ញើទៅ Telegram ភ្ញៀវ</span>
                    </a>
                    <button type="button" onclick="shareInvoiceDirect()" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white py-2.5 px-3 rounded-xl font-semibold text-xs sm:text-sm flex items-center justify-center gap-2 transition shadow">
                        <span>📤 ផ្ញើផ្ទាល់ (Share / WhatsApp)</span>
                    </button>
                </div>
                <p id="tgLinkDisplay" class="text-[11px] text-center text-slate-400 break-all"></p>
            </div>
        </div>
    </div>

    <script>
        const todayStr = new Date().toISOString().split('T')[0];
        const currentMonthStr = todayStr.slice(0, 7);
        const currentYearStr = todayStr.slice(0, 4);

        let exchangeRate = parseFloat(localStorage.getItem('kfood_acleda_rate')) || 4050;
        let stockAlertThreshold = parseFloat(localStorage.getItem('kfood_stock_alert_threshold'));
        if (isNaN(stockAlertThreshold)) stockAlertThreshold = 10;

        let customers = JSON.parse(localStorage.getItem('kfood_customers')) || [
            { id: 1, name: 'បងវុទ្ធី', type: 'ម៉ូយប្រចាំ', phone: '068730333', telegram: '', location: 'តាមខេត្ត', delivery: 'តាក់ស៊ី', quotaQty: 50, quotaUnit: 'kg' },
            { id: 2, name: 'តំណាងចែកចាយ ភ្នំពេញ', type: 'តំណាងចែកចាយខេត្ត', phone: '098765432', telegram: 'Dackgrill116', location: 'ភ្នំពេញ', delivery: 'វិរៈប៊ុនថាំ', quotaQty: 200, quotaUnit: 'kg' }
        ];

        let products = JSON.parse(localStorage.getItem('kfood_products_khr')) || [
            { id: 1, name: 'ទាកក 1.1kg', unit: 'ក្បាល', batch: 'LOT-2026-12A', expiry: '2027-06-30', costKhr: 14000, wholesaleKhr: 18000, retailKhr: 22000, stock: 120 },
            { id: 2, name: 'ម្សៅបំពងស្រួយ 1kg', unit: 'kg', batch: 'LOT-2026-11B', expiry: '2027-05-15', costKhr: 7500, wholesaleKhr: 10000, retailKhr: 12000, stock: 85 },
            { id: 3, name: 'គ្រឿងប្រឡាក់ទាអាំង 1L', unit: 'លីត្រ', batch: 'LOT-2026-12C', expiry: '2027-03-20', costKhr: 10000, wholesaleKhr: 14000, retailKhr: 18000, stock: 40 }
        ];

        let sales = JSON.parse(localStorage.getItem('kfood_sales_khr')) || [
            { id: 129131, date: todayStr, customerId: 1, productId: 1, items: 'ទាកក 1.1kg', qty: 10, amountKhr: 180000, paidAmountKhr: 180000, paid: 'បង់រួច', delivery: 'ផ្ញើរួចរាល់' }
        ];

        sales = sales.map(s => {
            if (typeof s.paidAmountKhr === 'undefined' || s.paidAmountKhr === null) {
                s.paidAmountKhr = s.paid === 'បង់រួច' ? parseFloat(s.amountKhr || 0) : 0;
            }
            return s;
        });

        let stockClosings = JSON.parse(localStorage.getItem('kfood_stock_closings')) || [];
        let finances = JSON.parse(localStorage.getItem('kfood_finances_khr')) || [
            { id: 1, date: todayStr, type: 'ចំណាយ', category: 'ទិញវត្ថុធាតុដើម / ស្តុក', desc: 'ទិញគ្រឿងទេស និងសម្ភារៈវេចខ្ចប់', amountKhr: 100000 }
        ];

        let customLogo = localStorage.getItem('kfood_logo') || '';
        let shopSettings = JSON.parse(localStorage.getItem('kfood_shop_settings')) || {
            contact: 'ក្រុងបាត់ដំបង, ខេត្តបាត់ដំបង',
            khqr: ''
        };
        let cloudConfig = JSON.parse(localStorage.getItem('kfood_cloud_config')) || {
            url: '',
            key: ''
        };

        let currentInvoiceString = '';
        let pendingDeleteAction = null;
        let incomeExpenseChartInstance = null;
        let topProductsChartInstance = null;

        document.getElementById('exchangeRateInput').value = exchangeRate;
        document.getElementById('stockAlertThresholdInput').value = stockAlertThreshold;
        document.getElementById('customerQuotaMonth').value = currentMonthStr;
        document.getElementById('financeMonthInput').value = currentMonthStr;
        const yearSel = document.getElementById('financeYearInput');
        for (let y = 2024; y <= 2030; y++) {
            yearSel.innerHTML += `<option value="${y}" ${y == currentYearStr ? 'selected' : ''}>ឆ្នាំ ${y}</option>`;
        }

        function escapeSingleQuote(str) {
            return String(str || '').replace(/\\/g, '\\\\').replace(/'/g, "\\'");
        }

        function formatKhr(val) {
            const num = Math.round(parseFloat(val || 0));
            return `${num < 0 ? '-' : ''}${Math.abs(num).toLocaleString('en-US')} ៛`;
        }

        function formatUsdFromKhr(khrVal) {
            const num = parseFloat(khrVal || 0) / exchangeRate;
            return `${num < 0 ? '-' : ''}$${Math.abs(num).toFixed(2)}`;
        }

        function formatDualKhrPrimary(khrVal) {
            return `<span class="font-bold text-slate-800 block">${formatKhr(khrVal)}</span><span class="text-[11px] font-medium text-slate-400 block">${formatUsdFromKhr(khrVal)}</span>`;
        }

        function updateExchangeRate() {
            const val = parseFloat(document.getElementById('exchangeRateInput').value);
            if (val && val > 0) {
                exchangeRate = val;
                localStorage.setItem('kfood_acleda_rate', exchangeRate);
                refreshAllViews();
            }
        }

        function updateStockAlertThreshold() {
            const val = parseFloat(document.getElementById('stockAlertThresholdInput').value);
            if (!isNaN(val) && val >= 0) {
                stockAlertThreshold = val;
                localStorage.setItem('kfood_stock_alert_threshold', stockAlertThreshold);
                refreshAllViews();
            }
        }

        async function fetchAcledaRate() {
            const btn = document.getElementById('btnSyncAcleda');
            btn.innerText = '⏳...';
            try {
                const res = await fetch('https://open.er-api.com/v6/latest/USD');
                const data = await res.json();
                if (data && data.rates && data.rates.KHR) {
                    exchangeRate = Math.round(data.rates.KHR);
                    document.getElementById('exchangeRateInput').value = exchangeRate;
                    localStorage.setItem('kfood_acleda_rate', exchangeRate);
                    refreshAllViews();
                    alert(`បានធ្វើបច្ចុប្បន្នភាពអត្រាប្តូរប្រាក់៖ $1 = ${exchangeRate.toLocaleString('en-US')} ៛`);
                } else {
                    throw new Error('No rate');
                }
            } catch (e) {
                alert('មិនអាចទាញយកទិន្នន័យអនឡាញបានទេ។ សូមវាយបញ្ចូលអត្រា ACLEDA ផ្ទាល់ក្នុងប្រអប់ខាងលើ។');
            } finally {
                btn.innerText = '🔄 ហាងឆេង';
            }
        }

        function applyCustomLogo() {
            if (customLogo) {
                document.getElementById('brandLogoContainer').innerHTML = `<img src="${customLogo}" class="w-full h-full object-cover">`;
                document.getElementById('appFavicon').href = customLogo;
                document.getElementById('appleTouchIcon').href = customLogo;
            }
        }

        function uploadCustomLogo(event) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(e) {
                const img = new Image();
                img.onload = function() {
                    const canvas = document.createElement('canvas');
                    canvas.width = 192; canvas.height = 192;
                    canvas.getContext('2d').drawImage(img, 0, 0, 192, 192);
                    customLogo = canvas.toDataURL('image/png');
                    localStorage.setItem('kfood_logo', customLogo);
            
        function resetCustomLogo() {
            customLogo = '';
            localStorage.removeItem('kfood_logo');
            document.getElementById('brandLogoContainer').innerHTML = `<span class="text-[10px] leading-none tracking-tight text-blue-900">Kfood</span><span class="text-sm leading-none text-rose-600 mt-0.5">116</span>`;
            document.getElementById('invLogoSlot').innerHTML = `<span>Kfood</span><span class="text-amber-400">116</span>`;
            const defIcon = generateDefaultPngIcon(192);
            document.getElementById('appFavicon').href = defIcon;
            document.getElementById('appleTouchIcon').href = defIcon;
            setupPwaManifest();
            alert('បានត្រឡប់ទៅ Icon ដើមវិញរួចរាល់!');
        }

        function shareInvoiceDirect() {
            const textToSend = document.getElementById('invoicePreviewTextarea').value || currentInvoiceString;
            copyTextReliable(textToSend);
            if (navigator.share) {
                navigator.share({
                    title: 'វិក្កយបត្រ Kfood 116',
                    text: textToSend
                }).catch(() => {});
            } else {
                const waUrl = `https://wa.me/?text=${encodeURIComponent(textToSend)}`;
                window.open(waUrl, '_blank', 'noopener,noreferrer');
            }
        }

        if ('serviceWorker' in navigator && (window.location.protocol === 'https:' || window.location.hostname === 'localhost' || window.location.hostname === '127.0.0.1')) {
            const swCode = `
                self.addEventListener('install', (e) => { self.skipWaiting(); });
                self.addEventListener('activate', (e) => { e.waitUntil(self.clients.claim()); });
                self.addEventListener('fetch', (event) => {
                    if (event.request.method !== 'GET') return;
                    event.respondWith(
                        caches.match(event.request).then((cached) => cached || fetch(event.request).catch(() => cached))
                    );
                });
            `;
            const swBlob = new Blob([swCode], { type: 'application/javascript' });
            navigator.serviceWorker.register(URL.createObjectURL(swBlob)).catch(() => {});
        }

        if (window.matchMedia && window.matchMedia('(display-mode: standalone)').matches) {
            const installBtn = document.getElementById('btnInstallPwa');
            if (installBtn) installBtn.classList.add('hidden');
        }

        applyCustomLogo();
                    setupPwaManifest();
                    alert('បានប្តូរ Icon / Logo ផ្ទាល់ខ្លួនរួចរាល់!');
                };
                img.src = e.target.result;
            };
            reader.readAsDataURL(file);
        }

        function refreshAllViews() {
            document.getElementById('rateInfoSub').innerText = `ACLEDA: $1 = ${exchangeRate.toLocaleString('en-US')} ៛`;
            updateDashboard();
            renderCustomers();
            renderSales();
            renderStock();
            renderFinance();
            renderAnalyticsCharts();
        }

        function saveData() {
            localStorage.setItem('kfood_customers', JSON.stringify(customers));
            localStorage.setItem('kfood_products_khr', JSON.stringify(products));
            localStorage.setItem('kfood_sales_khr', JSON.stringify(sales));
            localStorage.setItem('kfood_stock_closings', JSON.stringify(stockClosings));
            localStorage.setItem('kfood_finances_khr', JSON.stringify(finances));
            refreshAllViews();
        }

        function formatPhoneDisplay(phone) {
            let digits = (phone || '').replace(/\D/g, '');
            if (digits.startsWith('0')) return '+855' + digits.substring(1);
            if (digits.startsWith('855')) return '+' + digits;
            return phone;
        }

        function getTelegramLink(phone, username) {
            const rawUser = String(username || '').trim();
            if (rawUser !== '') {
                const matchUser = rawUser.match(/(?:https?:\/\/)?(?:t\.me|telegram\.me)\/([^/?#\s]+)/i);
                const cleanUser = (matchUser ? matchUser[1] : rawUser).replace(/^@/, '').trim();
                if (cleanUser) return `https://t.me/${cleanUser}`;
            }
            let cleanPhone = String(phone || '').replace(/\D/g, '');
            if (cleanPhone.startsWith('00855')) cleanPhone = cleanPhone.substring(2);
            if (cleanPhone.startsWith('0')) cleanPhone = '855' + cleanPhone.substring(1);
            return cleanPhone ? `https://t.me/+${cleanPhone}` : 'https://t.me/';
        }

        function getSaleBalanceKhr(s) {
            const total = parseFloat(s.amountKhr || 0);
            const paid = parseFloat(s.paidAmountKhr || 0);
            return Math.max(0, total - paid);
        }

        function isProductExpiringSoon(expiryStr) {
            if (!expiryStr) return false;
            const expDate = new Date(expiryStr);
            const now = new Date();
            const diffDays = Math.ceil((expDate - now) / (1000 * 60 * 60 * 24));
            return diffDays <= 30;
        }

        function updateDashboard() {
            const collectedSalesKhr = sales.reduce((sum, s) => sum + parseFloat(s.paidAmountKhr || 0), 0);
            const otherIncKhr = finances.filter(f => f.type === 'ចំណូលផ្សេងៗ').reduce((sum, f) => sum + parseFloat(f.amountKhr || 0), 0);
            const totalExpKhr = finances.filter(f => f.type === 'ចំណាយ').reduce((sum, f) => sum + parseFloat(f.amountKhr || 0), 0);
            const totalDebtKhr = sales.reduce((sum, s) => sum + getSaleBalanceKhr(s), 0);

            const lowStockCount = products.filter(p => parseFloat(p.stock) <= stockAlertThreshold).length;
            const expSoonCount = products.filter(p => isProductExpiringSoon(p.expiry)).length;

            const totalRevKhr = collectedSalesKhr + otherIncKhr;
            document.getElementById('statRevenueKhr').innerText = formatKhr(totalRevKhr);
            document.getElementById('statRevenueUsd').innerText = formatUsdFromKhr(totalRevKhr);

            document.getElementById('statExpenseKhr').innerText = formatKhr(totalExpKhr);
            document.getElementById('statExpenseUsd').innerText = formatUsdFromKhr(totalExpKhr);

            document.getElementById('statDebtKhr').innerText = formatKhr(totalDebtKhr);
            document.getElementById('statDebtUsd').innerText = formatUsdFromKhr(totalDebtKhr);

            document.getElementById('statStockAlerts').innerText = `${lowStockCount} ជិតអស់ / ${expSoonCount} ផុត`;

            updateRepeatOrderStats();
            renderDashboardWatchlists();
        }

        function renderDashboardWatchlists() {
            const debtListEl = document.getElementById('dashboardDebtList');
            const unpaidSales = sales.filter(s => getSaleBalanceKhr(s) > 0).slice().reverse();
            if (unpaidSales.length === 0) {
                debtListEl.innerHTML = `<p class="text-slate-400 py-3 text-center">មិនមានអតិថិជនជំពាក់ប្រាក់ទេ 🎉</p>`;
            } else {
                debtListEl.innerHTML = unpaidSales.slice(0, 5).map(s => {
                    const c = customers.find(x => x.id == s.customerId) || { name: 'ភ្ញៀវទូទៅ' };
                    const bal = getSaleBalanceKhr(s);
                    return `
                        <div class="flex justify-between items-center p-2.5 rounded-xl bg-amber-50/70 border border-amber-200/70">
                            <div>
                                <span class="font-bold text-slate-800">${c.name}</span>
                                <span class="text-slate-500 block text-[11px]">INV-${String(s.id).slice(-6)} • ${s.items}</span>
                            </div>
                            <div class="text-right">
                                <span class="font-bold text-rose-600 block">${formatKhr(bal)}</span>
                                <button type="button" onclick="openQuickPaymentModal(${s.id})" class="text-[10px] bg-emerald-600 text-white px-2 py-0.5 rounded font-semibold">💳 បង់ប្រាក់បន្ថែម</button>
                            </div>
                        </div>`;
                }).join('');
            }

            const stockListEl = document.getElementById('dashboardStockList');
            const alertProds = products.filter(p => parseFloat(p.stock) <= stockAlertThreshold || isProductExpiringSoon(p.expiry));
            if (alertProds.length === 0) {
                stockListEl.innerHTML = `<p class="text-slate-400 py-3 text-center">ស្តុកទំនិញទាំងអស់មានសុវត្ថិភាពល្អ ✅</p>`;
            } else {
                stockListEl.innerHTML = alertProds.slice(0, 5).map(p => {
                    const low = parseFloat(p.stock) <= stockAlertThreshold;
                    const exp = isProductExpiringSoon(p.expiry);
                    return `
                        <div class="flex justify-between items-center p-2.5 rounded-xl bg-rose-50/70 border border-rose-200/70">
                            <div>
                                <span class="font-bold text-slate-800">${p.name}</span>
                                <span class="text-slate-500 block text-[11px]">${p.batch ? 'Lot: ' + p.batch : ''} ${p.expiry ? '• EXP: ' + p.expiry : ''}</span>
                            </div>
                            <div class="text-right space-y-0.5">
                                ${low ? `<span class="inline-block bg-rose-100 text-rose-700 font-bold px-2 py-0.5 rounded text-[10px]">សល់ ${p.stock} ${p.unit}</span>` : ''}
                                ${exp ? `<span class="inline-block bg-amber-100 text-amber-800 font-bold px-2 py-0.5 rounded text-[10px]">ជិតផុត EXP</span>` : ''}
                            </div>
                        </div>`;
                }).join('');
            }
        }

        function renderAnalyticsCharts() {
            if (typeof Chart === 'undefined') return;

            const months = [];
            const now = new Date();
            for (let i = 5; i >= 0; i--) {
                const d = new Date(now.getFullYear(), now.getMonth() - i, 1);
                months.push(`${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}`);
            }

            const incomeData = months.map(m => {
                const sInc = sales.filter(s => (s.date || '').startsWith(m)).reduce((sum, s) => sum + parseFloat(s.paidAmountKhr || 0), 0);
                const oInc = finances.filter(f => f.type === 'ចំណូលផ្សេងៗ' && (f.date || '').startsWith(m)).reduce((sum, f) => sum + parseFloat(f.amountKhr || 0), 0);
                return sInc + oInc;
            });

            const expenseData = months.map(m => {
                return finances.filter(f => f.type === 'ចំណាយ' && (f.date || '').startsWith(m)).reduce((sum, f) => sum + parseFloat(f.amountKhr || 0), 0);
            });

            const ctx1 = document.getElementById('incomeExpenseChart');
            if (ctx1) {
                if (incomeExpenseChartInstance) incomeExpenseChartInstance.destroy();
                incomeExpenseChartInstance = new Chart(ctx1, {
                    type: 'bar',
                    data: {
                        labels: months,
                        datasets: [
                            { label: 'ចំណូល (៛)', data: incomeData, backgroundColor: '#10b981', borderRadius: 6 },
                            { label: 'ចំណាយ (៛)', data: expenseData, backgroundColor: '#f43f5e', borderRadius: 6 }
                        ]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        plugins: { legend: { position: 'top' } },
                        scales: { y: { beginAtZero: true } }
                    }
                });
            }

            const productTotals = {};
            sales.forEach(s => {
                const key = s.items || 'ផ្សេងៗ';
                productTotals[key] = (productTotals[key] || 0) + parseFloat(s.amountKhr || 0);
            });
            const sortedProds = Object.entries(productTotals).sort((a, b) => b[1] - a[1]).slice(0, 5);
            const prodLabels = sortedProds.length ? sortedProds.map(x => x[0]) : ['មិនទាន់មានទិន្នន័យ'];
            const prodValues = sortedProds.length ? sortedProds.map(x => x[1]) : [1];

            const ctx2 = document.getElementById('topProductsChart');
            if (ctx2) {
                if (topProductsChartInstance) topProductsChartInstance.destroy();
                topProductsChartInstance = new Chart(ctx2, {
                    type: 'doughnut',
                    data: {
                        labels: prodLabels,
                        datasets: [{
                            data: prodValues,
                            backgroundColor: ['#1d4ed8', '#10b981', '#f59e0b', '#8b5cf6', '#ec4899'],
                            borderWidth: 2
                        }]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        plugins: { legend: { position: 'bottom', labels: { boxWidth: 12, font: { size: 11 } } } }
                    }
                });
            }
        }

        function getCustomerMonthlyOrderedQty(customerId, monthStr) {
            return sales.filter(s => s.customerId == customerId && (s.date || '').startsWith(monthStr)).reduce((sum, s) => sum + parseFloat(s.qty || 1), 0);
        }

        function getCustomerTotalOrderCount(customerId) {
            return sales.filter(s => s.customerId == customerId).length;
        }

        function getCustomerMonthlyOrderCount(customerId, monthStr) {
            return sales.filter(s => s.customerId == customerId && (s.date || '').startsWith(monthStr)).length;
        }

        function updateRepeatOrderStats() {
            const targetMonth = (document.getElementById('customerQuotaMonth') && document.getElementById('customerQuotaMonth').value) || currentMonthStr;
            let totalOrdersWithCust = 0;
            let repeatCustomersCount = 0;
            let repeatOrdersCount = 0;
            let monthRepeatCustCount = 0;
            let monthRepeatOrdersCount = 0;

            customers.forEach(c => {
                const cnt = getCustomerTotalOrderCount(c.id);
                totalOrdersWithCust += cnt;
                if (cnt >= 2) {
                    repeatCustomersCount += 1;
                    repeatOrdersCount += (cnt - 1);
                }
                const mCnt = getCustomerMonthlyOrderCount(c.id, targetMonth);
                if (mCnt >= 2) {
                    monthRepeatCustCount += 1;
                    monthRepeatOrdersCount += (mCnt - 1);
                }
            });

            document.getElementById('statTotalCustomerOrders').innerText = `${totalOrdersWithCust} ដង`;
            document.getElementById('statRepeatCustomersCount').innerText = `${repeatCustomersCount} នាក់`;
            document.getElementById('statRepeatOrdersTotal').innerText = `${repeatOrdersCount} ដង`;
            document.getElementById('statMonthRepeatLabel').innerText = `កម្មង់ម្តងទៀតខែ ${targetMonth}`;
            document.getElementById('statMonthRepeatOrders').innerText = `${monthRepeatCustCount} នាក់ / ${monthRepeatOrdersCount} ដង`;

            document.getElementById('dashRepeatSummary').innerText = `${repeatCustomersCount} នាក់ / ${repeatOrdersCount} ដង`;
            document.getElementById('dashRepeatMonthSub').innerText = `ខែ ${targetMonth}: ${monthRepeatCustCount} នាក់ (${monthRepeatOrdersCount} ដង)`;
        }

        function renderCustomers() {
            updateRepeatOrderStats();
            const query = document.getElementById('searchCustomer').value.toLowerCase();
            const targetMonth = document.getElementById('customerQuotaMonth').value || currentMonthStr;
            const repeatFilter = document.getElementById('filterRepeatCustomer').value;
            const grid = document.getElementById('customersGrid');
            grid.innerHTML = '';

            customers.filter(c => {
                const matches = c.name.toLowerCase().includes(query) || c.phone.includes(query) || (c.location || '').toLowerCase().includes(query) || (c.delivery || '').toLowerCase().includes(query);
                if (!matches) return false;
                if (repeatFilter === 'repeat') return getCustomerTotalOrderCount(c.id) >= 2;
                return true;
            }).forEach(c => {
                const totalOrderCount = getCustomerTotalOrderCount(c.id);
                const repeatAgainCount = Math.max(0, totalOrderCount - 1);
                const monthOrderCount = getCustomerMonthlyOrderCount(c.id, targetMonth);
                const monthRepeatCount = Math.max(0, monthOrderCount - 1);

                const repeatBadgeHtml = totalOrderCount >= 2
                    ? `<div class="flex flex-wrap gap-1 mt-1.5">
                        <span class="inline-flex items-center gap-1 bg-emerald-100 text-emerald-800 border border-emerald-300 text-[11px] font-bold px-2 py-0.5 rounded-full">🔁 ម្តងទៀត ${repeatAgainCount} ដង (សរុប ${totalOrderCount})</span>
                        <span class="inline-flex items-center gap-1 bg-sky-100 text-sky-800 border border-sky-200 text-[10px] font-semibold px-2 py-0.5 rounded-full">ខែ ${targetMonth}: ${monthOrderCount} ដង${monthRepeatCount > 0 ? ' (ម្តងទៀត ' + monthRepeatCount + ')' : ''}</span>
                       </div>`
                    : `<div class="flex flex-wrap gap-1 mt-1.5">
                        <span class="inline-flex items-center gap-1 bg-slate-100 text-slate-600 text-[11px] font-medium px-2 py-0.5 rounded-full">🛒 កម្មង់ ${totalOrderCount} ដង</span>
                        <span class="inline-flex items-center gap-1 bg-sky-50 text-sky-700 text-[10px] font-medium px-2 py-0.5 rounded-full">ខែ ${targetMonth}: ${monthOrderCount} ដង</span>
                       </div>`;

                const tgLink = getTelegramLink(c.phone, c.telegram);
                const badgeColor = c.type === 'តំណាងចែកចាយខេត្ត' ? 'bg-purple-100 text-purple-700' : (c.type === 'ម៉ូយប្រចាំ' ? 'bg-blue-100 text-blue-700' : 'bg-slate-100 text-slate-700');

                const orderedQty = getCustomerMonthlyOrderedQty(c.id, targetMonth);
                const quotaQty = parseFloat(c.quotaQty || 0);
                const quotaUnit = c.quotaUnit || 'kg';
                let quotaHtml = '';

                if (quotaQty > 0) {
                    const pct = Math.min(100, Math.round((orderedQty / quotaQty) * 100));
                    const isOver = orderedQty > quotaQty;
                    const barColor = isOver ? 'bg-rose-500' : (pct >= 80 ? 'bg-amber-500' : 'bg-emerald-500');
                    const statusText = isOver ? `<span class="text-rose-600 font-bold">លើសកំណត់ (+${(orderedQty - quotaQty).toFixed(1)} ${quotaUnit})</span>` : `នៅសល់ ${(quotaQty - orderedQty).toFixed(1)} ${quotaUnit}`;
                    quotaHtml = `
                        <div class="mt-3 bg-white p-2.5 rounded-xl border border-slate-200">
                            <div class="flex justify-between text-[11px] mb-1">
                                <span class="font-semibold text-slate-700">🎯 កូតាខែ ${targetMonth}:</span>
                                <span class="font-bold ${isOver ? 'text-rose-600' : 'text-blue-700'}">${orderedQty} / ${quotaQty} ${quotaUnit}</span>
                            </div>
                            <div class="w-full bg-slate-200 rounded-full h-2">
                                <div class="${barColor} h-2 rounded-full" style="width: ${pct}%"></div>
                            </div>
                            <div class="flex justify-between items-center mt-1 text-[10px] text-slate-500">
                                <span>${statusText}</span>
                                <button type="button" onclick="openEditQuotaModal(${c.id})" class="text-blue-600 underline font-medium">កែប្រែកូតា</button>
                            </div>
                        </div>`;
                } else {
                    quotaHtml = `
                        <div class="mt-3 bg-white p-2 rounded-xl border border-dashed border-slate-300 flex justify-between items-center text-[11px]">
                            <span class="text-slate-500">កម្មង់ខែ ${targetMonth}: <b>${orderedQty} ${quotaUnit}</b> (មិនកំណត់)</span>
                            <button type="button" onclick="openEditQuotaModal(${c.id})" class="text-blue-600 underline font-medium">+ កំណត់កូតា</button>
                        </div>`;
                }

                grid.innerHTML += `
                    <div class="border border-slate-200 rounded-2xl p-4 hover:shadow-md transition bg-slate-50/70 flex flex-col justify-between">
                        <div>
                            <div class="flex justify-between items-start gap-2">
                                <div>
                                    <h3 class="font-bold text-base text-slate-800">${c.name}</h3>
                                    ${repeatBadgeHtml}
                                </div>
                                <span class="text-xs px-2.5 py-0.5 rounded-full font-medium ${badgeColor} shrink-0">${c.type}</span>
                            </div>
                            <div class="mt-2.5 space-y-1 text-xs text-slate-600">
                                <p>📞 ទូរស័ព្ទ: <span class="font-semibold text-slate-800">${formatPhoneDisplay(c.phone)}</span></p>
                                ${c.telegram ? `<p>✈️ Telegram: <span class="text-sky-600 font-medium">@${c.telegram.replace(/^@/, '')}</span></p>` : ''}
                                <p>📍 ទីតាំង: ${c.location || '-'}</p>
                                <p>🚚 ដឹកជញ្ជូន: <span class="font-medium text-slate-800">${c.delivery || '-'}</span></p>
                            </div>
                            ${quotaHtml}
                        </div>
                        <div class="mt-4 pt-3 border-t border-slate-200 flex justify-between items-center gap-2">
                            <a href="${tgLink}" target="_blank" rel="noopener noreferrer" class="bg-sky-500 hover:bg-sky-600 text-white text-xs px-3.5 py-2 rounded-xl font-medium flex items-center gap-1.5 shadow-xs">
                                <span>✈️ ឆាត Telegram</span>
                            </a>
                            <div class="flex items-center gap-1.5">
                                <button type="button" onclick="openEditCustomerModal(${c.id})" class="bg-amber-50 text-amber-700 border border-amber-200 hover:bg-amber-100 text-xs px-2.5 py-1.5 rounded-xl font-semibold">✏️ កែប្រែ</button>
                                <button type="button" onclick="askDeleteCustomer(${c.id}, '${escapeSingleQuote(c.name)}')" class="text-rose-500 hover:text-rose-700 text-xs px-2.5 py-1 rounded hover:bg-rose-50 font-medium">លុប</button>
                            </div>
                        </div>
                    </div>`;
            });
        }

        function renderSales() {
            const q = (document.getElementById('searchSalesInput')?.value || '').toLowerCase();
            const payFilter = document.getElementById('filterSalePaymentStatus')?.value || 'all';
            const tbody = document.getElementById('salesTableBody');
            tbody.innerHTML = '';

            sales.slice().reverse().filter(s => {
                const cust = customers.find(c => c.id == s.customerId) || { name: 'ភ្ញៀវទូទៅ' };
                const invCode = `inv-${String(s.id).slice(-6)}`;
                const matchesText = invCode.includes(q) || cust.name.toLowerCase().includes(q) || (s.items || '').toLowerCase().includes(q);
                if (!matchesText) return false;

                const total = parseFloat(s.amountKhr || 0);
                const paid = parseFloat(s.paidAmountKhr || 0);
                const bal = Math.max(0, total - paid);
                if (payFilter === 'paid') return bal === 0;
                if (payFilter === 'partial') return paid > 0 && bal > 0;
                if (payFilter === 'unpaid') return paid === 0 && total > 0;
                return true;
            }).forEach(s => {
                const cust = customers.find(c => c.id == s.customerId) || { name: 'ភ្ញៀវទូទៅ', phone: '', telegram: '' };
                const total = parseFloat(s.amountKhr || 0);
                const paid = parseFloat(s.paidAmountKhr || 0);
                const bal = Math.max(0, total - paid);

                let statusBadge = '';
                if (bal === 0) {
                    statusBadge = `<span class="bg-emerald-100 text-emerald-800 text-[11px] px-2 py-0.5 rounded-full font-bold">✅ បង់រួច 100%</span>`;
                } else if (paid > 0) {
                    statusBadge = `<span class="bg-amber-100 text-amber-800 text-[11px] px-2 py-0.5 rounded-full font-bold">⏳ បង់ខ្លះ (សល់ ${formatKhr(bal)})</span>`;
                } else {
                    statusBadge = `<span class="bg-rose-100 text-rose-800 text-[11px] px-2 py-0.5 rounded-full font-bold">❗ នៅជំពាក់ ${formatKhr(bal)}</span>`;
                }

                const delivBadge = s.delivery === 'ផ្ញើរួចរាល់' ? 'bg-blue-100 text-blue-700' : 'bg-amber-100 text-amber-700';
                const invCode = `INV-${String(s.id).slice(-6)}`;
                const qtyLabel = s.qty ? ` (x${s.qty})` : '';

                tbody.innerHTML += `
                    <tr class="hover:bg-slate-50">
                        <td class="p-3 whitespace-nowrap text-xs">
                            <span class="font-bold text-slate-800 block">${invCode}</span>
                            <span class="text-slate-400">${s.date}</span>
                            ${Array.isArray(s.mergedOrders) && s.mergedOrders.length > 1 ? `<span class="inline-block mt-0.5 bg-indigo-100 text-indigo-800 text-[10px] font-bold px-1.5 py-0.5 rounded">បញ្ចូល ${s.mergedOrders.length} ថ្ងៃ</span>` : ''}
                        </td>
                        <td class="p-3 font-semibold text-slate-800">${cust.name}</td>
                        <td class="p-3 text-slate-600">${s.items}${qtyLabel}</td>
                        <td class="p-3 whitespace-nowrap">${formatDualKhrPrimary(total)}</td>
                        <td class="p-3 whitespace-nowrap">
                            ${statusBadge}
                            <span class="block text-[11px] text-slate-500 mt-0.5">បានបង់៖ ${formatKhr(paid)}</span>
                        </td>
                        <td class="p-3">
                            <button type="button" onclick="toggleDelivery(${s.id})" class="text-xs px-2.5 py-1 rounded-full font-medium ${delivBadge}">${s.delivery}</button>
                        </td>
                        <td class="p-3 text-center space-x-1 whitespace-nowrap">
                            <button type="button" onclick="openQuickPaymentModal(${s.id})" class="bg-emerald-50 text-emerald-700 border border-emerald-200 hover:bg-emerald-100 px-2.5 py-1 rounded-lg text-xs font-semibold">💳 ទូទាត់/បង់មុន</button>
                            <button type="button" onclick="openInvoiceModal(${s.id})" class="bg-sky-50 text-sky-700 border border-sky-200 hover:bg-sky-100 px-2.5 py-1 rounded-lg text-xs font-semibold">🧾 វិក្កយបត្រ</button>
                            ${bal > 0 ? `<button type="button" onclick="openMergeInvoicesModal(${s.customerId}, ${s.id})" class="bg-indigo-50 text-indigo-700 border border-indigo-200 hover:bg-indigo-100 px-2.5 py-1 rounded-lg text-xs font-semibold">🔗 បញ្ចូលវិក្កយបត្រ</button>` : ''}
                            <button type="button" onclick="openEditSaleModal(${s.id})" class="bg-amber-50 text-amber-700 border border-amber-200 hover:bg-amber-100 px-2.5 py-1 rounded-lg text-xs font-semibold">✏️ កែប្រែ</button>
                            <button type="button" onclick="askDeleteSale(${s.id}, '${invCode}')" class="text-rose-500 hover:underline text-xs font-medium px-1">លុប</button>
                        </td>
                    </tr>`;
            });
        }

        function getProductTypesList(p) {
            if (Array.isArray(p.productTypes) && p.productTypes.length > 0) return p.productTypes;
            if (p.productType && typeof p.productType === 'string') {
                return p.productType.split(',').map(x => x.trim()).filter(Boolean);
            }
            return [];
        }

        function renderStock() {
            let totalCostKhr = 0;
            let totalWholesaleKhr = 0;

            let marinateCount = 0, marinateQty = 0, marinateCost = 0;
            let marinateUnits = new Set();
            let glazeCount = 0, glazeQty = 0, glazeCost = 0;
            let glazeUnits = new Set();

            products.forEach(p => {
                const qty = Math.max(0, parseFloat(p.stock || 0));
                const cost = parseFloat(p.costKhr || 0);
                totalCostKhr += qty * cost;
                totalWholesaleKhr += qty * parseFloat(p.wholesaleKhr || 0);

                const allowSplitRow = isDuckSeasoningName(p.name);
                const types = allowSplitRow ? getProductTypesList(p) : [];
                const hasM = allowSplitRow && types.includes('ទឹកប្រឡាក់');
                const hasG = allowSplitRow && types.includes('ទឹកលាប');
                const pM = hasM ? (typeof p.marinateStock === 'number' ? Math.max(0, p.marinateStock) : (hasG ? 0 : qty)) : 0;
                const pG = hasG ? (typeof p.glazeStock === 'number' ? Math.max(0, p.glazeStock) : (hasM ? 0 : qty)) : 0;

                if (hasM) {
                    marinateCount += 1;
                    marinateQty += pM;
                    marinateCost += pM * cost;
                    if (p.unit) marinateUnits.add(p.unit);
                }
                if (hasG) {
                    glazeCount += 1;
                    glazeQty += pG;
                    glazeCost += pG * cost;
                    if (p.unit) glazeUnits.add(p.unit);
                }
            });

            const mUnitLabel = marinateUnits.size === 1 ? Array.from(marinateUnits)[0] : 'ឯកតា';
            const gUnitLabel = glazeUnits.size === 1 ? Array.from(glazeUnits)[0] : 'ឯកតា';
            document.getElementById('statMarinateDetail').innerText = `${marinateCount} មុខទំនិញ`;
            document.getElementById('statMarinateQty').innerText = `${marinateQty} ${mUnitLabel}`;
            document.getElementById('statMarinateCost').innerText = `តម្លៃដើម: ${formatKhr(marinateCost)}`;

            document.getElementById('statGlazeDetail').innerText = `${glazeCount} មុខទំនិញ`;
            document.getElementById('statGlazeQty').innerText = `${glazeQty} ${gUnitLabel}`;
            document.getElementById('statGlazeCost').innerText = `តម្លៃដើម: ${formatKhr(glazeCost)}`;

            const expectedProfitKhr = totalWholesaleKhr - totalCostKhr;
            document.getElementById('statTotalStockCostKhr').innerText = formatKhr(totalCostKhr);
            document.getElementById('statTotalStockCostUsd').innerText = formatUsdFromKhr(totalCostKhr);
            document.getElementById('statTotalStockWholesaleKhr').innerText = formatKhr(totalWholesaleKhr);
            document.getElementById('statTotalStockWholesaleUsd').innerText = formatUsdFromKhr(totalWholesaleKhr);
            document.getElementById('statExpectedStockProfitKhr').innerText = formatKhr(expectedProfitKhr);
            document.getElementById('statExpectedStockProfitUsd').innerText = formatUsdFromKhr(expectedProfitKhr);

            const alertBanner = document.getElementById('stockAlertBanner');
            const alertItems = products.filter(p => parseFloat(p.stock) <= stockAlertThreshold || isProductExpiringSoon(p.expiry));
            if (alertItems.length > 0) {
                const tags = alertItems.map(item => {
                    const qtyNum = parseFloat(item.stock);
                    const msgs = [];
                    if (qtyNum <= 0) msgs.push('អស់ស្តុក (0)');
                    else if (qtyNum <= stockAlertThreshold) msgs.push(`សល់ ${item.stock} ${item.unit}`);
                    if (isProductExpiringSoon(item.expiry)) msgs.push(`EXP: ${item.expiry}`);
                    return `<span class="inline-flex items-center gap-1 bg-white border border-rose-200 text-rose-700 font-bold px-2.5 py-1 rounded-lg text-xs">⚠️ ${item.name}: ${msgs.join(' | ')}</span>`;
                }).join(' ');
                alertBanner.classList.remove('hidden');
                alertBanner.innerHTML = `<div class="font-bold text-rose-800 mb-1.5">🚨 ជូនដំណឹងស្តុកជិតអស់ ឬ ជិតផុតកំណត់ (≤ ${stockAlertThreshold} / EXP ≤ ៣០ ថ្ងៃ)៖</div><div class="flex flex-wrap gap-1.5">${tags}</div>`;
            } else {
                alertBanner.classList.add('hidden');
            }

            const filterEl = document.getElementById('filterStockProductType');
            const prevFilterVal = filterEl ? filterEl.value : 'all';
            if (filterEl) {
                const uniqueNames = Array.from(new Set(products.map(p => String(p.name || '').trim()).filter(Boolean)));
                const productOptionsHtml = uniqueNames.map(n => {
                    const safeVal = 'prod:' + n.replace(/"/g, '&quot;');
                    return `<option value="${safeVal}">📦 ${n}</option>`;
                }).join('');
                filterEl.innerHTML = `
                    <option value="all">មុខទំនិញទាំងអស់ (${products.length} មុខ)</option>
                    <optgroup label="ច្រោះតាមប្រភេទ">
                        <option value="type:ទឹកប្រឡាក់">🥣 តែប្រភេទ «ទឹកប្រឡាក់»</option>
                        <option value="type:ទឹកលាប">🍯 តែប្រភេទ «ទឹកលាប»</option>
                    </optgroup>
                    <optgroup label="ច្រោះតាមមុខទំនិញនីមួយៗ">
                        ${productOptionsHtml}
                    </optgroup>
                `;
                const validValues = new Set(['all', 'type:ទឹកប្រឡាក់', 'type:ទឹកលាប', ...uniqueNames.map(n => 'prod:' + n)]);
                filterEl.value = validValues.has(prevFilterVal) ? prevFilterVal : 'all';
            }
            const activeFilter = filterEl ? filterEl.value : 'all';
            const tbody = document.getElementById('stockTableBody');
            tbody.innerHTML = '';
            products.filter(p => {
                if (activeFilter === 'all') return true;
                if (activeFilter.startsWith('type:')) {
                    const targetType = activeFilter.slice(5);
                    return getProductTypesList(p).includes(targetType);
                }
                if (activeFilter.startsWith('prod:')) {
                    const targetName = activeFilter.slice(5);
                    return String(p.name || '').trim() === targetName;
                }
                return true;
            }).forEach(p => {
                const qtyNum = parseFloat(p.stock);
                const isOut = qtyNum <= 0;
                const isLow = qtyNum <= stockAlertThreshold;
                const isExp = isProductExpiringSoon(p.expiry);
                const rowClass = isOut ? 'bg-rose-50/70' : (isLow || isExp ? 'bg-amber-50/50' : 'hover:bg-slate-50');
                const stockBadge = isOut ? 'bg-rose-600 text-white font-bold' : (isLow ? 'bg-rose-100 text-rose-700 font-bold border border-rose-300' : 'bg-emerald-100 text-emerald-700 font-bold');
                const costVal = parseFloat(p.costKhr || 0);

                tbody.innerHTML += `
                    <tr class="${rowClass}">
                        <td class="p-3">
                            <span class="font-bold text-slate-800 block">${p.name}</span>
                            <div class="flex flex-wrap gap-1 mt-0.5">
                                ${(Array.isArray(p.productTypes) ? p.productTypes : (p.productType ? [p.productType] : [])).map(t =>
                                    `<span class="text-[10px] bg-indigo-100 text-indigo-800 px-1.5 py-0.5 rounded font-semibold">${t}</span>`
                                ).join('')}
                                ${p.batch ? `<span class="text-[10px] bg-slate-200 text-slate-700 px-1.5 py-0.5 rounded font-medium">Lot: ${p.batch}</span>` : ''}
                                ${p.expiry ? `<span class="text-[10px] ${isExp ? 'bg-rose-100 text-rose-700 font-bold' : 'bg-blue-50 text-blue-700'} px-1.5 py-0.5 rounded">EXP: ${p.expiry}</span>` : ''}
                            </div>
                        </td>
                        <td class="p-3 text-slate-600">${p.unit}</td>
                        <td class="p-3 whitespace-nowrap">
                            <span class="font-bold text-amber-800 block">${formatKhr(costVal)}</span>
                            <span class="text-[11px] text-slate-400 block">${formatUsdFromKhr(costVal)}</span>
                        </td>
                        <td class="p-3 whitespace-nowrap">
                            <span class="font-bold text-emerald-700 block">${formatKhr(p.wholesaleKhr)}</span>
                            <span class="text-[11px] text-slate-400 block">${formatUsdFromKhr(p.wholesaleKhr)}</span>
                        </td>
                        <td class="p-3 whitespace-nowrap">
                            <span class="font-bold text-blue-700 block">${formatKhr(p.retailKhr)}</span>
                            <span class="text-[11px] text-slate-400 block">${formatUsdFromKhr(p.retailKhr)}</span>
                        </td>
                        <td class="p-3 whitespace-nowrap">
                            <span class="px-2.5 py-1 rounded-full text-xs ${stockBadge}">${p.stock} ${p.unit} ${isOut ? '🚨' : (isLow ? '⚠️' : '')}</span>
                            ${(isDuckSeasoningName(p.name) && (getProductTypesList(p).includes('ទឹកប្រឡាក់') || getProductTypesList(p).includes('ទឹកលាប'))) ? `
                                <div class="text-[10px] text-slate-600 mt-1 space-y-0.5">
                                    ${getProductTypesList(p).includes('ទឹកប្រឡាក់') ? `<div class="text-indigo-800 font-semibold">🥣 ទឹកប្រឡាក់: ${typeof p.marinateStock === 'number' ? p.marinateStock : (getProductTypesList(p).includes('ទឹកលាប') ? 0 : p.stock)} ${p.unit}</div>` : ''}
                                    ${getProductTypesList(p).includes('ទឹកលាប') ? `<div class="text-amber-800 font-semibold">🍯 ទឹកលាប: ${typeof p.glazeStock === 'number' ? p.glazeStock : (getProductTypesList(p).includes('ទឹកប្រឡាក់') ? 0 : p.stock)} ${p.unit}</div>` : ''}
                                </div>
                            ` : ''}
                        </td>
                        <td class="p-3 text-center space-x-1 whitespace-nowrap">
                            <button type="button" onclick="quickAddStock(${p.id})" class="bg-emerald-50 text-emerald-700 border border-emerald-200 hover:bg-emerald-100 px-2 py-1 rounded-lg text-xs font-semibold">+ ស្តុក</button>
                            <button type="button" onclick="openEditProductModal(${p.id})" class="bg-amber-50 text-amber-700 border border-amber-200 hover:bg-amber-100 px-2 py-1 rounded-lg text-xs font-semibold">✏️ កែប្រែ</button>
                            <button type="button" onclick="askDeleteProduct(${p.id}, '${escapeSingleQuote(p.name)}')" class="text-rose-500 hover:underline text-xs font-medium px-1">លុប</button>
                        </td>
                    </tr>`;
            });

            const closingBody = document.getElementById('stockClosingBody');
            closingBody.innerHTML = '';
            stockClosings.slice().reverse().forEach(log => {
                const diff = parseFloat(log.actualQty) - parseFloat(log.systemQty);
                const diffColor = diff < 0 ? 'text-rose-600 font-bold' : (diff > 0 ? 'text-emerald-600 font-bold' : 'text-slate-600');
                closingBody.innerHTML += `
                    <tr>
                        <td class="p-2.5">${log.date}</td>
                        <td class="p-2.5 font-medium">${log.productName}</td>
                        <td class="p-2.5">${log.systemQty}</td>
                        <td class="p-2.5 font-bold">${log.actualQty}</td>
                        <td class="p-2.5 ${diffColor}">${diff > 0 ? '+' + diff : diff}</td>
                        <td class="p-2.5 text-slate-500">${log.note || '-'}</td>
                    </tr>`;
            });
        }

        function toggleFinanceFilter() {
            const type = document.getElementById('financePeriodType').value;
            document.getElementById('financeMonthInput').classList.toggle('hidden', type !== 'month');
            document.getElementById('financeYearInput').classList.toggle('hidden', type !== 'year');
            renderFinance();
        }

        function renderFinance() {
            const type = document.getElementById('financePeriodType').value;
            const filterPrefix = type === 'month' ? (document.getElementById('financeMonthInput').value || currentMonthStr) : (document.getElementById('financeYearInput').value || currentYearStr);

            const periodSales = sales.filter(s => (s.date || '').startsWith(filterPrefix));
            const salesCollectedKhr = periodSales.reduce((sum, s) => sum + parseFloat(s.paidAmountKhr || 0), 0);

            const periodFinances = finances.filter(f => (f.date || '').startsWith(filterPrefix));
            const otherIncomeKhr = periodFinances.filter(f => f.type === 'ចំណូលផ្សេងៗ').reduce((sum, f) => sum + parseFloat(f.amountKhr || 0), 0);
            const totalExpenseKhr = periodFinances.filter(f => f.type === 'ចំណាយ').reduce((sum, f) => sum + parseFloat(f.amountKhr || 0), 0);

            const totalIncomeKhr = salesCollectedKhr + otherIncomeKhr;
            const netProfitKhr = totalIncomeKhr - totalExpenseKhr;

            document.getElementById('finTotalIncomeKhr').innerText = formatKhr(totalIncomeKhr);
            document.getElementById('finTotalIncomeUsd').innerText = formatUsdFromKhr(totalIncomeKhr);
            document.getElementById('finTotalExpenseKhr').innerText = formatKhr(totalExpenseKhr);
            document.getElementById('finTotalExpenseUsd').innerText = formatUsdFromKhr(totalExpenseKhr);

            const profitKhrEl = document.getElementById('finNetProfitKhr');
            const profitUsdEl = document.getElementById('finNetProfitUsd');
            profitKhrEl.innerText = formatKhr(netProfitKhr);
            profitUsdEl.innerText = formatUsdFromKhr(netProfitKhr);
            profitKhrEl.className = `text-2xl font-bold mt-1 ${netProfitKhr >= 0 ? 'text-blue-700' : 'text-rose-600'}`;

            const tbody = document.getElementById('financeTableBody');
            tbody.innerHTML = '';

            if (salesCollectedKhr > 0) {
                tbody.innerHTML += `
                    <tr class="bg-emerald-50/40">
                        <td class="p-3 text-xs text-slate-500">${filterPrefix}</td>
                        <td class="p-3"><span class="bg-emerald-100 text-emerald-700 text-xs px-2 py-0.5 rounded-full font-semibold">ចំណូលពីការលក់</span></td>
                        <td class="p-3 text-slate-700">ទទួលប្រាក់ពីការលក់ (${periodSales.length} វិក្កយបត្រ)</td>
                        <td class="p-3 text-slate-600">ប្រាក់បានទទួលជាក់ស្តែងក្នុងគ្រា</td>
                        <td class="p-3 whitespace-nowrap">${formatDualKhrPrimary(salesCollectedKhr)}</td>
                        <td class="p-3 text-center text-xs text-slate-400">ស្វ័យប្រវត្តិ</td>
                    </tr>`;
            }

            periodFinances.slice().reverse().forEach(f => {
                const isExp = f.type === 'ចំណាយ';
                const badge = isExp ? 'bg-rose-100 text-rose-700' : 'bg-emerald-100 text-emerald-700';
                tbody.innerHTML += `
                    <tr class="hover:bg-slate-50">
                        <td class="p-3 text-xs text-slate-500">${f.date}</td>
                        <td class="p-3"><span class="${badge} text-xs px-2 py-0.5 rounded-full font-semibold">${f.type}</span></td>
                        <td class="p-3 font-medium text-slate-700">${f.category}</td>
                        <td class="p-3 text-slate-600">${f.desc}</td>
                        <td class="p-3 whitespace-nowrap">${formatDualKhrPrimary(isExp ? -Math.abs(f.amountKhr) : Math.abs(f.amountKhr))}</td>
                        <td class="p-3 text-center">
                            <button type="button" onclick="askDeleteFinance(${f.id}, '${escapeSingleQuote(f.desc)}')" class="text-rose-500 hover:underline text-xs font-medium">លុប</button>
                        </td>
                    </tr>`;
            });
        }

        function downloadCsvFile(filename, rows) {
            const lineSep = String.fromCharCode(10);
            const csvContent = "\uFEFF" + rows.map(r => r.map(cell => `"${String(cell ?? '').replace(/"/g, '""')}"`).join(",")).join(lineSep);
            const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = filename;
            document.body.appendChild(a);
            a.click();
            a.remove();
        }

        function exportSalesCsv() {
            const rows = [["លេខវិក្កយបត្រ", "កាលបរិច្ឆេទ", "អតិថិជន", "មុខទំនិញ", "បរិមាណ", "តម្លៃសរុប (៛)", "បានបង់ (៛)", "នៅជំពាក់ (៛)", "សរុប ($)", "ដឹកជញ្ជូន"]];
            sales.forEach(s => {
                const c = customers.find(x => x.id == s.customerId) || { name: 'ភ្ញៀវទូទៅ' };
                const bal = getSaleBalanceKhr(s);
                rows.push([`INV-${String(s.id).slice(-6)}`, s.date, c.name, s.items, s.qty || 1, s.amountKhr, s.paidAmountKhr || 0, bal, (s.amountKhr / exchangeRate).toFixed(2), s.delivery]);
            });
            downloadCsvFile(`Kfood116_Sales_${todayStr}.csv`, rows);
        }

        function exportFinanceCsv() {
            const rows = [["កាលបរិច្ឆេទ", "ប្រភេទ", "ផ្នែក", "បរិយាយ", "ទឹកប្រាក់ (៛)", "ទឹកប្រាក់ ($)"]];
            sales.forEach(s => {
                if (parseFloat(s.paidAmountKhr || 0) > 0) {
                    const c = customers.find(x => x.id == s.customerId) || { name: 'ភ្ញៀវទូទៅ' };
                    rows.push([s.date, "ចំណូលលក់", "ការលក់ទំនិញ", `INV-${String(s.id).slice(-6)} - ${c.name}`, s.paidAmountKhr, (s.paidAmountKhr / exchangeRate).toFixed(2)]);
                }
            });
            finances.forEach(f => {
                rows.push([f.date, f.type, f.category, f.desc, f.amountKhr, (f.amountKhr / exchangeRate).toFixed(2)]);
            });
            downloadCsvFile(`Kfood116_Finance_${todayStr}.csv`, rows);
        }

        function switchTab(tab) {
            ['dashboard', 'sales', 'customers', 'stock', 'finance'].forEach(t => {
                document.getElementById(`view-${t}`).classList.toggle('hidden', t !== tab);
                document.getElementById(`tab-${t}`).className = t === tab
                    ? 'px-4 py-2.5 rounded-xl text-xs md:text-sm font-semibold nav-pill-active whitespace-nowrap transition'
                    : 'px-4 py-2.5 rounded-xl text-xs md:text-sm font-semibold text-slate-600 hover:bg-slate-100 whitespace-nowrap transition';
            });
            if (tab === 'dashboard') renderAnalyticsCharts();
        }

        function toggleCustomDelivery() {
            const sel = document.getElementById('custDeliverySelect').value;
            const customInput = document.getElementById('custDeliveryCustom');
            customInput.classList.toggle('hidden', sel !== 'ផ្សេងៗ');
            customInput.required = (sel === 'ផ្សេងៗ');
        }

        function openCustomerModal() {
            document.getElementById('editCustId').value = '';
            document.getElementById('customerModalTitle').innerText = 'បន្ថែមព័ត៌មានភ្ញៀវ / ម៉ូយប្រចាំ';
            document.getElementById('custName').value = '';
            document.getElementById('custType').value = 'ម៉ូយប្រចាំ';
            document.getElementById('custPhone').value = '';
            document.getElementById('custTelegram').value = '';
            document.getElementById('custLocation').value = '';
            document.getElementById('custDeliverySelect').value = 'វិរៈប៊ុនថាំ';
            document.getElementById('custDeliveryCustom').value = '';
            document.getElementById('custQuotaQty').value = '0';
            document.getElementById('custQuotaUnit').value = 'kg';
            toggleCustomDelivery();
            document.getElementById('customerModal').classList.replace('hidden', 'flex');
        }

        function openEditCustomerModal(custId) {
            const c = customers.find(x => String(x.id) === String(custId));
            if (!c) return;
            document.getElementById('editCustId').value = c.id;
            document.getElementById('customerModalTitle').innerText = '✏️ កែប្រែព័ត៌មានភ្ញៀវ / ម៉ូយប្រចាំ';
            document.getElementById('custName').value = c.name || '';
            document.getElementById('custType').value = c.type || 'ម៉ូយប្រចាំ';
            document.getElementById('custPhone').value = c.phone || '';
            document.getElementById('custTelegram').value = c.telegram || '';
            document.getElementById('custLocation').value = c.location || '';

            const standardDeliveries = ['វិរៈប៊ុនថាំ', 'តាក់ស៊ី', 'ដឹកផ្ទាល់'];
            const delivVal = c.delivery || 'វិរៈប៊ុនថាំ';
            if (standardDeliveries.includes(delivVal)) {
                document.getElementById('custDeliverySelect').value = delivVal;
                document.getElementById('custDeliveryCustom').value = '';
            } else {
                document.getElementById('custDeliverySelect').value = 'ផ្សេងៗ';
                document.getElementById('custDeliveryCustom').value = delivVal;
            }
            document.getElementById('custQuotaQty').value = c.quotaQty || 0;
            document.getElementById('custQuotaUnit').value = c.quotaUnit || 'kg';
            toggleCustomDelivery();
            document.getElementById('customerModal').classList.replace('hidden', 'flex');
        }

        function closeCustomerModal() { document.getElementById('customerModal').classList.replace('flex', 'hidden'); }

        function saveCustomer(e) {
            e.preventDefault();
            const editId = document.getElementById('editCustId').value;
            const selDelivery = document.getElementById('custDeliverySelect').value;
            const customDelivery = document.getElementById('custDeliveryCustom').value.trim();
            const custData = {
                name: document.getElementById('custName').value.trim(),
                type: document.getElementById('custType').value,
                phone: document.getElementById('custPhone').value.trim(),
                telegram: document.getElementById('custTelegram').value.trim(),
                location: document.getElementById('custLocation').value.trim(),
                delivery: selDelivery === 'ផ្សេងៗ' ? (customDelivery || 'ផ្សេងៗ') : selDelivery,
                quotaQty: parseFloat(document.getElementById('custQuotaQty').value) || 0,
                quotaUnit: document.getElementById('custQuotaUnit').value.trim() || 'kg'
            };

            if (editId) {
                const idx = customers.findIndex(x => String(x.id) === String(editId));
                if (idx !== -1) {
                    customers[idx] = { ...customers[idx], ...custData };
                }
            } else {
                customers.push({
                    id: Date.now(),
                    ...custData
                });
            }
            e.target.reset();
            closeCustomerModal();
            saveData();
        }

        function openEditQuotaModal(custId) {
            const c = customers.find(x => x.id === custId);
            if (!c) return;
            document.getElementById('editQuotaCustId').value = c.id;
            document.getElementById('editQuotaCustName').innerText = `អតិថិជន៖ ${c.name}`;
            document.getElementById('editQuotaQtyInput').value = c.quotaQty || 0;
            document.getElementById('editQuotaUnitInput').value = c.quotaUnit || 'kg';
            document.getElementById('editQuotaModal').classList.replace('hidden', 'flex');
        }
        function closeEditQuotaModal() { document.getElementById('editQuotaModal').classList.replace('flex', 'hidden'); }

        function saveEditedQuota(e) {
            e.preventDefault();
            const id = parseInt(document.getElementById('editQuotaCustId').value);
            const c = customers.find(x => x.id === id);
            if (c) {
                c.quotaQty = parseFloat(document.getElementById('editQuotaQtyInput').value) || 0;
                c.quotaUnit = document.getElementById('editQuotaUnitInput').value.trim() || 'kg';
                saveData();
            }
            closeEditQuotaModal();
        }

        function populateSaleDropdowns() {
            document.getElementById('saleCustomerId').innerHTML = customers.map(c => `<option value="${c.id}">${c.name} (${c.type})</option>`).join('');
        }

        function buildProductOptionsHtml(selectedProdId) {
            return `<option value="">-- ជ្រើសពីស្តុក (ឬវាយឈ្មោះ) --</option>` + products.map(p =>
                `<option value="${p.id}" ${String(p.id) === String(selectedProdId) ? 'selected' : ''}>${p.name} (សល់: ${p.stock} ${p.unit})</option>`
            ).join('');
        }

        function addSaleLineItemRow(itemData) {
            const container = document.getElementById('saleLineItemsContainer');
            const custId = document.getElementById('saleCustomerId').value;
            const c = customers.find(x => x.id == custId);
            const isWholesale = c && (c.type === 'ម៉ូយប្រចាំ' || c.type === 'តំណាងចែកចាយខេត្ត');

            const rowDiv = document.createElement('div');
            rowDiv.className = 'sale-line-row bg-white border border-slate-200 rounded-xl p-2.5 space-y-2 shadow-2xs';
            const prodId = itemData?.productId || '';
            const nameVal = itemData?.name || '';
            const qtyVal = itemData?.qty ?? 1;
            const unitPriceVal = itemData?.unitPriceKhr ?? '';
            const lineTotalVal = itemData?.lineTotalKhr ?? ((parseFloat(qtyVal) || 0) * (parseFloat(unitPriceVal) || 0));

            rowDiv.innerHTML = `
                <div class="flex gap-1.5 items-center">
                    <select onchange="onLineProductChange(this, ${isWholesale ? 'true' : 'false'})" class="line-prod-select flex-1 border border-slate-300 rounded-lg p-1.5 text-xs bg-white">
                        ${buildProductOptionsHtml(prodId)}
                    </select>
                    <select class="line-stock-subtype border border-indigo-200 rounded-lg p-1.5 text-xs bg-indigo-50/50 font-semibold text-indigo-900">
                        <option value="auto" ${(!itemData?.stockSubtype || itemData?.stockSubtype === 'auto') ? 'selected' : ''}>ស្តុកសរុប</option>
                        <option value="marinate" ${itemData?.stockSubtype === 'marinate' ? 'selected' : ''}>🥣 ទឹកប្រឡាក់</option>
                        <option value="glaze" ${itemData?.stockSubtype === 'glaze' ? 'selected' : ''}>🍯 ទឹកលាប</option>
                    </select>
                    <button type="button" onclick="removeSaleLineItemRow(this)" class="text-rose-500 hover:bg-rose-50 px-2 py-1 rounded-lg text-xs font-bold" title="លុបជួរនេះ">✕</button>
                </div>
                <input type="text" value="${String(nameVal).replace(/"/g, '&quot;')}" oninput="recalcMultiItemSaleTotals(false)" placeholder="ឈ្មោះមុខទំនិញ (ឧ. ទាកក 1.1kg)" class="line-item-name w-full border border-slate-300 rounded-lg p-1.5 text-xs font-medium">
                <div class="grid grid-cols-3 gap-2">
                    <div>
                        <label class="text-[10px] text-slate-500 block">ចំនួន</label>
                        <input type="number" step="0.1" min="0.1" value="${qtyVal}" oninput="onLineQtyOrPriceChange(this)" class="line-item-qty w-full border border-slate-300 rounded-lg p-1.5 text-xs">
                    </div>
                    <div>
                        <label class="text-[10px] text-slate-500 block">តម្លៃឯកតា (៛)</label>
                        <input type="number" step="100" value="${unitPriceVal}" oninput="onLineQtyOrPriceChange(this)" placeholder="0" class="line-item-unit w-full border border-slate-300 rounded-lg p-1.5 text-xs font-semibold text-emerald-700">
                    </div>
                    <div>
                        <label class="text-[10px] text-slate-500 block">សរុបជួរ (៛)</label>
                        <input type="number" step="100" value="${lineTotalVal}" oninput="recalcMultiItemSaleTotals(false)" placeholder="0" class="line-item-total w-full border border-blue-300 rounded-lg p-1.5 text-xs font-bold text-blue-800 bg-blue-50/30">
                    </div>
                </div>
            `;
            container.appendChild(rowDiv);
            recalcMultiItemSaleTotals(true);
        }

        function removeSaleLineItemRow(btn) {
            const container = document.getElementById('saleLineItemsContainer');
            if (container.querySelectorAll('.sale-line-row').length <= 1) {
                alert('ត្រូវមានមុខទំនិញយ៉ាងហោចណាស់ ១ មុខក្នុងវិក្កយបត្រ។');
                return;
            }
            btn.closest('.sale-line-row').remove();
            recalcMultiItemSaleTotals(true);
        }

        function onLineProductChange(selectEl, isWholesale) {
            const row = selectEl.closest('.sale-line-row');
            const p = products.find(x => x.id == selectEl.value);
            if (!p) return;
            row.querySelector('.line-item-name').value = p.name;
            row.querySelector('.line-item-unit').value = isWholesale ? p.wholesaleKhr : p.retailKhr;
            onLineQtyOrPriceChange(row.querySelector('.line-item-qty'));
        }

        function onLineQtyOrPriceChange(inputEl) {
            const row = inputEl.closest('.sale-line-row');
            const qty = parseFloat(row.querySelector('.line-item-qty').value) || 0;
            const unit = parseFloat(row.querySelector('.line-item-unit').value) || 0;
            row.querySelector('.line-item-total').value = Math.round(qty * unit);
            recalcMultiItemSaleTotals(true);
        }

        function collectSaleLineItems() {
            const rows = Array.from(document.querySelectorAll('#saleLineItemsContainer .sale-line-row'));
            return rows.map(row => {
                const prodSelect = row.querySelector('.line-prod-select');
                const subtypeSelect = row.querySelector('.line-stock-subtype');
                const stockSubtype = subtypeSelect ? subtypeSelect.value : 'auto';
                const prodId = prodSelect ? prodSelect.value : '';
                const p = products.find(x => x.id == prodId);
                const rawName = row.querySelector('.line-item-name').value.trim();
                const baseName = rawName || (p ? p.name : 'ទំនិញ');
                const subtypeSuffix = stockSubtype === 'marinate' ? ' [ទឹកប្រឡាក់]' : (stockSubtype === 'glaze' ? ' [ទឹកលាប]' : '');
                const name = baseName.includes('[ទឹកប្រឡាក់]') || baseName.includes('[ទឹកលាប]') ? baseName : (baseName + subtypeSuffix);
                const qty = parseFloat(row.querySelector('.line-item-qty').value) || 1;
                const unitPriceKhr = parseFloat(row.querySelector('.line-item-unit').value) || 0;
                const lineTotalKhr = parseFloat(row.querySelector('.line-item-total').value) || Math.round(qty * unitPriceKhr);
                return { productId: prodId || null, stockSubtype, name, qty, unitPriceKhr, lineTotalKhr };
            });
        }

        function recalcMultiItemSaleTotals(autoSyncPaid) {
            const items = collectSaleLineItems();
            const totalKhr = items.reduce((sum, it) => sum + (parseFloat(it.lineTotalKhr) || 0), 0);
            const totalQty = items.reduce((sum, it) => sum + (parseFloat(it.qty) || 0), 0);
            const summaryText = items.map(it => `${it.name} (x${it.qty})`).join(', ');

            document.getElementById('saleItems').value = summaryText;
            document.getElementById('saleQty').value = totalQty || 1;
            document.getElementById('saleProductSelect').value = items[0]?.productId || '';
            document.getElementById('saleUnitPriceKhr').value = items[0]?.unitPriceKhr || 0;

            document.getElementById('saleAmountKhr').value = totalKhr;
            document.getElementById('saleAmountUsd').value = (totalKhr / exchangeRate).toFixed(2);
            if (autoSyncPaid && !document.getElementById('editSaleId').value) {
                document.getElementById('salePaidAmountKhr').value = totalKhr;
            }
            updateSaleBalancePreview();
        }

        function openSaleModal() {
            populateSaleDropdowns();
            document.getElementById('editSaleId').value = '';
            document.getElementById('saleModalTitle').innerText = 'កត់ត្រាការលក់ថ្មី (Kfood 116)';
            document.getElementById('btnSaveSaleSubmit').innerText = 'រក្សាទុកការលក់';
            document.getElementById('saleDate').value = new Date().toISOString().split('T')[0];
            document.getElementById('saleLineItemsContainer').innerHTML = '';
            addSaleLineItemRow();
            document.getElementById('salePaidAmountKhr').value = '0';
            document.getElementById('saleBalanceDueDisplay').value = '0 ៛';
            document.getElementById('salePaymentMethod').value = 'សាច់ប្រាក់ (Cash)';
            document.getElementById('saleExtraInstallmentKhr').value = '';
            document.getElementById('salePaymentNote').value = '';
            document.getElementById('saleDelivery').value = 'កំពុងរៀបចំ';
            document.getElementById('saleAppendToUnpaidCheckbox').checked = false;
            toggleSaleAppendTargetSelect();
            onSaleCustomerChange();
            document.getElementById('saleModal').classList.replace('hidden', 'flex');
        }

        function openEditSaleModal(saleId) {
            const s = sales.find(x => x.id === saleId);
            if (!s) return;
            populateSaleDropdowns();
            document.getElementById('editSaleId').value = s.id;
            document.getElementById('saleModalTitle').innerText = `✏️ កែប្រែការលក់ (INV-${String(s.id).slice(-6)})`;
            document.getElementById('btnSaveSaleSubmit').innerText = 'រក្សាទុកការកែប្រែ';
            document.getElementById('saleCustomerId').value = s.customerId;
            const editCust = customers.find(x => String(x.id) === String(s.customerId));
            document.getElementById('saleCustomerLocation').value = s.customerLocation || (editCust ? (editCust.location || '') : '');
            document.getElementById('updateCustomerDefaultLocation').checked = false;
            document.getElementById('saleDate').value = s.date;
            document.getElementById('saleLineItemsContainer').innerHTML = '';

            if (Array.isArray(s.lineItems) && s.lineItems.length > 0) {
                s.lineItems.forEach(it => addSaleLineItemRow(it));
            } else {
                const qty = parseFloat(s.qty || 1);
                const total = parseFloat(s.amountKhr || 0);
                addSaleLineItemRow({
                    productId: s.productId || '',
                    name: s.items,
                    qty: qty,
                    unitPriceKhr: qty > 0 ? Math.round(total / qty) : total,
                    lineTotalKhr: total
                });
            }

            document.getElementById('saleAmountKhr').value = s.amountKhr;
            document.getElementById('saleAmountUsd').value = (s.amountKhr / exchangeRate).toFixed(2);
            document.getElementById('salePaidAmountKhr').value = s.paidAmountKhr || 0;
            document.getElementById('salePaymentMethod').value = s.paymentMethod || 'សាច់ប្រាក់ (Cash)';
            document.getElementById('saleExtraInstallmentKhr').value = '';
            document.getElementById('salePaymentNote').value = s.paymentNote || '';
            updateSaleBalancePreview();
            document.getElementById('saleDelivery').value = s.delivery;
            checkCustomerQuotaWarning();
            document.getElementById('saleModal').classList.replace('hidden', 'flex');
        }

        function closeSaleModal() { document.getElementById('saleModal').classList.replace('flex', 'hidden'); }

        function setSaleDepositPercent(pct) {
            const total = parseFloat(document.getElementById('saleAmountKhr').value) || 0;
            const deposit = Math.round((total * (pct / 100)) / 100) * 100;
            document.getElementById('salePaidAmountKhr').value = deposit;
            updateSaleBalancePreview();
        }

        function applyExtraInstallmentPayment() {
            const total = parseFloat(document.getElementById('saleAmountKhr').value) || 0;
            const currentPaid = parseFloat(document.getElementById('salePaidAmountKhr').value) || 0;
            const extra = parseFloat(document.getElementById('saleExtraInstallmentKhr').value) || 0;
            if (extra <= 0) {
                alert('សូមបញ្ចូលចំនួនទឹកប្រាក់បង់បន្ថែមជាមុនសិន!');
                return;
            }
            const nextPaid = Math.min(total, currentPaid + extra);
            document.getElementById('salePaidAmountKhr').value = nextPaid;
            document.getElementById('saleExtraInstallmentKhr').value = '';
            updateSaleBalancePreview();
        }

        function openQuickPaymentModal(saleId) {
            const s = sales.find(x => x.id === saleId);
            if (!s) return;
            const c = customers.find(x => x.id == s.customerId) || { name: 'ភ្ញៀវទូទៅ' };
            const total = parseFloat(s.amountKhr || 0);
            const paid = parseFloat(s.paidAmountKhr || 0);
            const bal = Math.max(0, total - paid);

            document.getElementById('qpSaleId').value = s.id;
            document.getElementById('qpCustName').innerText = `👤 ${c.name}`;
            document.getElementById('qpInvInfo').innerText = `INV-${String(s.id).slice(-6)} • ${s.items}`;
            document.getElementById('qpTotalKhr').innerText = formatKhr(total);
            document.getElementById('qpPaidKhr').innerText = formatKhr(paid);
            document.getElementById('qpBalanceKhr').innerText = formatKhr(bal);
            document.getElementById('qpAddAmountKhr').value = bal > 0 ? bal : '';
            document.getElementById('qpMethod').value = s.paymentMethod || 'សាច់ប្រាក់ (Cash)';
            document.getElementById('qpDate').value = new Date().toISOString().split('T')[0];
            document.getElementById('qpNote').value = s.paymentNote || '';
            document.getElementById('quickPaymentModal').classList.replace('hidden', 'flex');
        }

        function closeQuickPaymentModal() {
            document.getElementById('quickPaymentModal').classList.replace('flex', 'hidden');
        }

        function fillQuickPaymentRemaining() {
            const s = sales.find(x => String(x.id) === String(document.getElementById('qpSaleId').value));
            if (!s) return;
            document.getElementById('qpAddAmountKhr').value = getSaleBalanceKhr(s);
        }

        function submitQuickPayment(e) {
            e.preventDefault();
            const saleId = document.getElementById('qpSaleId').value;
            const idx = sales.findIndex(x => String(x.id) === String(saleId));
            if (idx === -1) return;

            const s = sales[idx];
            const total = parseFloat(s.amountKhr || 0);
            const prevPaid = parseFloat(s.paidAmountKhr || 0);
            const addAmt = parseFloat(document.getElementById('qpAddAmountKhr').value) || 0;
            const method = document.getElementById('qpMethod').value;
            const payDate = document.getElementById('qpDate').value || todayStr;
            const noteText = document.getElementById('qpNote').value.trim();

            const newPaid = Math.min(total, prevPaid + addAmt);
            const historyEntry = { date: payDate, amountKhr: addAmt, method, note: noteText };
            const prevHistory = Array.isArray(s.paymentHistory) ? s.paymentHistory : [];

            sales[idx] = {
                ...s,
                paidAmountKhr: newPaid,
                paymentMethod: method,
                paymentNote: noteText || s.paymentNote || '',
                paymentHistory: [...prevHistory, historyEntry],
                paid: newPaid >= total ? 'បង់រួច' : 'នៅជំពាក់'
            };

            closeQuickPaymentModal();
            saveData();
        }

        function setSaleFullPaid() {
            const total = parseFloat(document.getElementById('saleAmountKhr').value) || 0;
            document.getElementById('salePaidAmountKhr').value = total;
            updateSaleBalancePreview();
        }

        function setSaleUnpaid() {
            document.getElementById('salePaidAmountKhr').value = 0;
            updateSaleBalancePreview();
        }

        function updateSaleBalancePreview() {
            const total = parseFloat(document.getElementById('saleAmountKhr').value) || 0;
            const paid = parseFloat(document.getElementById('salePaidAmountKhr').value) || 0;
            const bal = Math.max(0, total - paid);
            document.getElementById('saleBalanceDueDisplay').value = formatKhr(bal);
        }

        function checkCustomerQuotaWarning() {
            const custId = document.getElementById('saleCustomerId').value;
            const c = customers.find(x => x.id == custId);
            const banner = document.getElementById('saleQuotaBanner');
            if (!c || !parseFloat(c.quotaQty)) { banner.classList.add('hidden'); return; }
            const targetMonth = (document.getElementById('saleDate').value || todayStr).slice(0, 7);
            const used = getCustomerMonthlyOrderedQty(c.id, targetMonth);
            const rem = parseFloat(c.quotaQty) - used;
            banner.classList.remove('hidden');
            banner.innerHTML = `🎯 កូតាប្រចាំខែរបស់ <b>${c.name}</b>: បានកម្មង់ <b>${used} / ${c.quotaQty} ${c.quotaUnit}</b> (${rem >= 0 ? 'នៅសល់ ' + rem.toFixed(1) : 'លើស ' + Math.abs(rem).toFixed(1)} ${c.quotaUnit})`;
        }

        function syncSaleUsdFromKhr() {
            const khr = parseFloat(document.getElementById('saleAmountKhr').value);
            document.getElementById('saleAmountUsd').value = !isNaN(khr) ? (khr / exchangeRate).toFixed(2) : '';
            updateSaleBalancePreview();
        }

        function syncSaleKhrFromUsd() {
            const usd = parseFloat(document.getElementById('saleAmountUsd').value);
            document.getElementById('saleAmountKhr').value = !isNaN(usd) ? Math.round((usd * exchangeRate) / 100) * 100 : '';
            updateSaleBalancePreview();
        }

        function adjustStockForLineItems(lineItems, direction) {
            (lineItems || []).forEach(it => {
                if (it.productId) {
                    const p = products.find(x => x.id == it.productId);
                    if (p) {
                        const qtyVal = parseFloat(it.qty || 0);
                        const delta = qtyVal * direction;
                        const types = getProductTypesList(p);
                        const hasSplit = types.includes('ទឹកប្រឡាក់') || types.includes('ទឹកលាប');

                        if (it.stockSubtype === 'marinate') {
                            const curM = typeof p.marinateStock === 'number' ? p.marinateStock : parseFloat(p.stock || 0);
                            p.marinateStock = Math.max(0, curM + delta);
                            const curG = typeof p.glazeStock === 'number' ? p.glazeStock : 0;
                            p.stock = Math.max(0, p.marinateStock + (types.includes('ទឹកលាប') ? curG : 0));
                        } else if (it.stockSubtype === 'glaze') {
                            const curG = typeof p.glazeStock === 'number' ? p.glazeStock : parseFloat(p.stock || 0);
                            p.glazeStock = Math.max(0, curG + delta);
                            const curM = typeof p.marinateStock === 'number' ? p.marinateStock : 0;
                            p.stock = Math.max(0, p.glazeStock + (types.includes('ទឹកប្រឡាក់') ? curM : 0));
                        } else {
                            p.stock = Math.max(0, parseFloat(p.stock) + delta);
                            if (hasSplit && types.includes('ទឹកប្រឡាក់') && !types.includes('ទឹកលាប') && typeof p.marinateStock === 'number') {
                                p.marinateStock = Math.max(0, p.marinateStock + delta);
                            } else if (hasSplit && types.includes('ទឹកលាប') && !types.includes('ទឹកប្រឡាក់') && typeof p.glazeStock === 'number') {
                                p.glazeStock = Math.max(0, p.glazeStock + delta);
                            }
                        }
                    }
                }
            });
        }

        function saveSale(e) {
            e.preventDefault();
            recalcMultiItemSaleTotals(false);
            const lineItems = collectSaleLineItems();
            const editSaleId = document.getElementById('editSaleId').value;
            const custId = document.getElementById('saleCustomerId').value;
            const saleDate = document.getElementById('saleDate').value || todayStr;
            const qty = lineItems.reduce((sum, it) => sum + (parseFloat(it.qty) || 0), 0) || 1;
            const amountKhr = parseFloat(document.getElementById('saleAmountKhr').value) || 0;
            const paidAmountKhr = Math.min(amountKhr, parseFloat(document.getElementById('salePaidAmountKhr').value) || 0);
            const paymentMethod = document.getElementById('salePaymentMethod')?.value || 'សាច់ប្រាក់ (Cash)';
            const paymentNote = (document.getElementById('salePaymentNote')?.value || '').trim();
            const paidStatus = paidAmountKhr >= amountKhr ? 'បង់រួច' : 'នៅជំពាក់';
            const summaryItems = lineItems.map(it => `${it.name} (x${it.qty})`).join(', ');
            const c = customers.find(x => x.id == custId);
            const editedLocation = (document.getElementById('saleCustomerLocation')?.value || '').trim();
            const shouldUpdateCustDefault = document.getElementById('updateCustomerDefaultLocation')?.checked;
            if (c && shouldUpdateCustDefault) {
                c.location = editedLocation;
            }

            if (editSaleId) {
                const idx = sales.findIndex(x => x.id == editSaleId);
                if (idx !== -1) {
                    const oldSale = sales[idx];
                    if (Array.isArray(oldSale.lineItems) && oldSale.lineItems.length > 0) {
                        adjustStockForLineItems(oldSale.lineItems, +1);
                    } else if (oldSale.productId) {
                        const oldProd = products.find(x => x.id == oldSale.productId);
                        if (oldProd) oldProd.stock = parseFloat(oldProd.stock) + parseFloat(oldSale.qty || 1);
                    }
                    adjustStockForLineItems(lineItems, -1);

                    sales[idx] = {
                        ...oldSale,
                        date: saleDate,
                        customerId: custId,
                        customerLocation: editedLocation,
                        productId: lineItems[0]?.productId || null,
                        items: summaryItems,
                        lineItems: lineItems,
                        qty: qty,
                        amountKhr: amountKhr,
                        paidAmountKhr: paidAmountKhr,
                        paymentMethod: paymentMethod,
                        paymentNote: paymentNote,
                        paid: paidStatus,
                        delivery: document.getElementById('saleDelivery').value
                    };
                }
                closeSaleModal();
                saveData();
            } else {
                if (c && parseFloat(c.quotaQty) > 0) {
                    const targetMonth = saleDate.slice(0, 7);
                    const alreadyOrdered = getCustomerMonthlyOrderedQty(c.id, targetMonth);
                    if (alreadyOrdered + qty > parseFloat(c.quotaQty)) {
                        if (!confirm(`⚠️ ការកម្មង់នេះ (${alreadyOrdered + qty} ${c.quotaUnit}) លើសពីកូតាកំណត់ប្រចាំខែ (${c.quotaQty} ${c.quotaUnit}) របស់ ${c.name}!\nតើអ្នកនៅតែបន្តកត់ត្រាការលក់នេះមែនទេ?`)) return;
                    }
                }
                adjustStockForLineItems(lineItems, -1);
                const appendCheckbox = document.getElementById('saleAppendToUnpaidCheckbox');
                const targetUnpaidId = document.getElementById('saleAppendTargetSaleId')?.value;
                const newOrderCode = `INV-${String(Date.now()).slice(-6)}`;
                const datedLineItems = lineItems.map(it => ({
                    ...it,
                    orderDate: saleDate,
                    invCode: newOrderCode
                }));
                const newOrderEntry = {
                    invCode: newOrderCode,
                    date: saleDate,
                    items: summaryItems,
                    qty: qty,
                    amountKhr: amountKhr,
                    paidAmountKhr: paidAmountKhr,
                    lineItems: datedLineItems
                };

                if (appendCheckbox && appendCheckbox.checked && targetUnpaidId) {
                    const targetIdx = sales.findIndex(x => String(x.id) === String(targetUnpaidId));
                    if (targetIdx !== -1) {
                        const targetSale = sales[targetIdx];
                        const existingOrders = Array.isArray(targetSale.mergedOrders) && targetSale.mergedOrders.length > 0
                            ? targetSale.mergedOrders
                            : [{
                                invCode: `INV-${String(targetSale.id).slice(-6)}`,
                                date: targetSale.date,
                                items: targetSale.items,
                                qty: targetSale.qty || 1,
                                amountKhr: parseFloat(targetSale.amountKhr || 0),
                                paidAmountKhr: parseFloat(targetSale.paidAmountKhr || 0),
                                lineItems: (Array.isArray(targetSale.lineItems) && targetSale.lineItems.length > 0
                                    ? targetSale.lineItems
                                    : [{ name: targetSale.items, qty: targetSale.qty || 1, lineTotalKhr: parseFloat(targetSale.amountKhr || 0) }]
                                ).map(it => ({ ...it, orderDate: it.orderDate || targetSale.date, invCode: it.invCode || `INV-${String(targetSale.id).slice(-6)}` }))
                            }];

                        const updatedOrders = [...existingOrders, newOrderEntry];
                        const combinedLineItems = updatedOrders.flatMap(o => o.lineItems || []);
                        const combinedAmount = updatedOrders.reduce((sum, o) => sum + (parseFloat(o.amountKhr) || 0), 0);
                        const combinedPaid = updatedOrders.reduce((sum, o) => sum + (parseFloat(o.paidAmountKhr) || 0), 0);
                        const combinedQty = updatedOrders.reduce((sum, o) => sum + (parseFloat(o.qty) || 1), 0);

                        sales[targetIdx] = {
                            ...targetSale,
                            customerLocation: editedLocation || targetSale.customerLocation || '',
                            items: updatedOrders.map(o => `[${o.date}] ${o.items}`).join(' | '),
                            lineItems: combinedLineItems,
                            mergedOrders: updatedOrders,
                            qty: combinedQty,
                            amountKhr: combinedAmount,
                            paidAmountKhr: combinedPaid,
                            paid: combinedPaid >= combinedAmount ? 'បង់រួច' : 'នៅជំពាក់'
                        };

                        closeSaleModal();
                        saveData();
                        openInvoiceModal(targetSale.id);
                        return;
                    }
                }

                const newId = Date.now();
                sales.push({
                    id: newId,
                    date: saleDate,
                    customerId: custId,
                    customerLocation: editedLocation,
                    productId: lineItems[0]?.productId || null,
                    items: summaryItems,
                    lineItems: datedLineItems,
                    mergedOrders: [newOrderEntry],
                    qty: qty,
                    amountKhr: amountKhr,
                    paidAmountKhr: paidAmountKhr,
                    paid: paidStatus,
                    delivery: document.getElementById('saleDelivery').value
                });
                closeSaleModal();
                saveData();
                openInvoiceModal(newId);
            }
        }

        function toggleDelivery(id) {
            const s = sales.find(x => x.id === id);
            if (s) { s.delivery = s.delivery === 'កំពុងរៀបចំ' ? 'ផ្ញើរួចរាល់' : 'កំពុងរៀបចំ'; saveData(); }
        }

        function previewProdUsd() {
            document.getElementById('prodCostUsdHint').innerText = `≈ ${formatUsdFromKhr(document.getElementById('prodCostKhr').value)}`;
            document.getElementById('prodWholesaleUsdHint').innerText = `≈ ${formatUsdFromKhr(document.getElementById('prodWholesaleKhr').value)}`;
            document.getElementById('prodRetailUsdHint').innerText = `≈ ${formatUsdFromKhr(document.getElementById('prodRetailKhr').value)}`;
        }

        function isDuckSeasoningName(name) {
            const n = String(name || '').trim();
            return n.includes('គ្រឿងទាអាំង') || n.includes('គ្រឿងទា');
        }

        function updateSplitStockVisibilityForProductName() {
            const nameVal = document.getElementById('prodName').value;
            const sec = document.getElementById('prodSplitStockSection');
            const isMatch = isDuckSeasoningName(nameVal);
            sec.classList.toggle('hidden', !isMatch);
            if (!isMatch) {
                setProductTypeCheckboxes([]);
                document.getElementById('prodStockMarinate').value = '0';
                document.getElementById('prodStockGlaze').value = '0';
            }
        }

        function setProductTypeCheckboxes(typesArr) {
            const set = new Set(Array.isArray(typesArr) ? typesArr : []);
            document.querySelectorAll('.prod-type-checkbox').forEach(cb => {
                cb.checked = set.has(cb.value);
            });
            toggleSplitStockInputs();
        }

        function getSelectedProductTypes() {
            return Array.from(document.querySelectorAll('.prod-type-checkbox:checked')).map(cb => cb.value);
        }

        function toggleSplitStockInputs() {
            const hasM = document.getElementById('prodTypeMarinate').checked;
            const hasG = document.getElementById('prodTypeGlaze').checked;
            const mInp = document.getElementById('prodStockMarinate');
            const gInp = document.getElementById('prodStockGlaze');
            mInp.disabled = !hasM;
            gInp.disabled = !hasG;
            mInp.classList.toggle('opacity-50', !hasM);
            gInp.classList.toggle('opacity-50', !hasG);
        }

        function syncTotalStockFromSplit() {
            const hasM = document.getElementById('prodTypeMarinate').checked;
            const hasG = document.getElementById('prodTypeGlaze').checked;
            if (!hasM && !hasG) return;
            const mVal = hasM ? (parseFloat(document.getElementById('prodStockMarinate').value) || 0) : 0;
            const gVal = hasG ? (parseFloat(document.getElementById('prodStockGlaze').value) || 0) : 0;
            document.getElementById('prodStock').value = mVal + gVal;
        }

        function openProductModal() {
            document.getElementById('editProdId').value = '';
            document.getElementById('productModalTitle').innerText = 'បន្ថែមមុខទំនិញចូលស្តុក';
            document.getElementById('prodName').value = '';
            document.getElementById('prodStockMarinate').value = '0';
            document.getElementById('prodStockGlaze').value = '0';
            setProductTypeCheckboxes([]);
            document.getElementById('prodUnit').value = '';
            document.getElementById('prodStock').value = '0';
            document.getElementById('prodBatch').value = '';
            document.getElementById('prodExpiry').value = '';
            document.getElementById('prodCostKhr').value = '';
            document.getElementById('prodWholesaleKhr').value = '';
            document.getElementById('prodRetailKhr').value = '';
            updateSplitStockVisibilityForProductName();
            previewProdUsd();
            document.getElementById('productModal').classList.replace('hidden', 'flex');
        }

        function openEditProductModal(prodId) {
            const p = products.find(x => x.id === prodId);
            if (!p) return;
            document.getElementById('editProdId').value = p.id;
            document.getElementById('productModalTitle').innerText = '✏️ កែប្រែព័ត៌មាន និងតម្លៃទំនិញ';
            document.getElementById('prodName').value = p.name;
            const existingTypes = Array.isArray(p.productTypes) ? p.productTypes : (p.productType ? [p.productType] : []);
            const hasM = existingTypes.includes('ទឹកប្រឡាក់');
            const hasG = existingTypes.includes('ទឹកលាប');
            const totalStk = parseFloat(p.stock || 0);
            document.getElementById('prodStockMarinate').value = typeof p.marinateStock === 'number' ? p.marinateStock : (hasM && !hasG ? totalStk : 0);
            document.getElementById('prodStockGlaze').value = typeof p.glazeStock === 'number' ? p.glazeStock : (hasG && !hasM ? totalStk : 0);
            setProductTypeCheckboxes(existingTypes);
            document.getElementById('prodUnit').value = p.unit;
            document.getElementById('prodStock').value = p.stock;
            document.getElementById('prodBatch').value = p.batch || '';
            document.getElementById('prodExpiry').value = p.expiry || '';
            document.getElementById('prodCostKhr').value = p.costKhr || 0;
            document.getElementById('prodWholesaleKhr').value = p.wholesaleKhr;
            document.getElementById('prodRetailKhr').value = p.retailKhr;
            updateSplitStockVisibilityForProductName();
            previewProdUsd();
            document.getElementById('productModal').classList.replace('hidden', 'flex');
        }

        function closeProductModal() { document.getElementById('productModal').classList.replace('flex', 'hidden'); }

        function saveProduct(e) {
            e.preventDefault();
            const editId = document.getElementById('editProdId').value;
            const prodNameVal = document.getElementById('prodName').value;
            const allowSplit = isDuckSeasoningName(prodNameVal);
            const selectedTypes = allowSplit ? getSelectedProductTypes() : [];
            const hasM = allowSplit && selectedTypes.includes('ទឹកប្រឡាក់');
            const hasG = allowSplit && selectedTypes.includes('ទឹកលាប');
            const mStock = hasM ? (parseFloat(document.getElementById('prodStockMarinate').value) || 0) : 0;
            const gStock = hasG ? (parseFloat(document.getElementById('prodStockGlaze').value) || 0) : 0;
            const finalStock = (allowSplit && (hasM || hasG)) ? (mStock + gStock) : (parseFloat(document.getElementById('prodStock').value) || 0);

            const prodData = {
                name: document.getElementById('prodName').value,
                productTypes: selectedTypes,
                productType: selectedTypes.join(', '),
                marinateStock: mStock,
                glazeStock: gStock,
                unit: document.getElementById('prodUnit').value,
                stock: finalStock,
                batch: document.getElementById('prodBatch').value.trim(),
                expiry: document.getElementById('prodExpiry').value,
                costKhr: parseFloat(document.getElementById('prodCostKhr').value) || 0,
                wholesaleKhr: parseFloat(document.getElementById('prodWholesaleKhr').value) || 0,
                retailKhr: parseFloat(document.getElementById('prodRetailKhr').value) || 0
            };
            if (editId) {
                const idx = products.findIndex(x => x.id == editId);
                if (idx !== -1) products[idx] = { ...products[idx], ...prodData };
            } else {
                products.push({ id: Date.now(), ...prodData });
            }
            e.target.reset();
            closeProductModal();
            saveData();
        }

        function quickAddStock(prodId) {
            const p = products.find(x => x.id === prodId);
            if (!p) return;
            const addStr = prompt(`បញ្ចូលចំនួនស្តុកបន្ថែមសម្រាប់ «${p.name}» (${p.unit}):`, "10");
            if (addStr !== null && !isNaN(parseFloat(addStr))) {
                p.stock = parseFloat(p.stock) + parseFloat(addStr);
                saveData();
            }
        }

        function openCloseStockModal() {
            const sel = document.getElementById('closeStockProdId');
            if (products.length === 0) { alert('សូមបន្ថែមមុខទំនិញក្នុងស្តុកជាមុនសិន!'); return; }
            sel.innerHTML = products.map(p => `<option value="${p.id}">${p.name} (សល់ ${p.stock} ${p.unit})</option>`).join('');
            updateSystemStockPreview();
            document.getElementById('closeStockModal').classList.replace('hidden', 'flex');
        }
        function closeStockModalBox() { document.getElementById('closeStockModal').classList.replace('flex', 'hidden'); }

        function updateSystemStockPreview() {
            const p = products.find(x => x.id == document.getElementById('closeStockProdId').value);
            if (p) {
                document.getElementById('closeSystemQty').value = p.stock;
                document.getElementById('closeActualQty').value = p.stock;
            }
        }

        function submitStockClosing(e) {
            e.preventDefault();
            const p = products.find(x => x.id == document.getElementById('closeStockProdId').value);
            if (!p) return;
            const sysQty = parseFloat(p.stock);
            const actQty = parseFloat(document.getElementById('closeActualQty').value);
            stockClosings.push({ id: Date.now(), date: todayStr, productName: `${p.name} (${p.unit})`, systemQty: sysQty, actualQty: actQty, note: document.getElementById('closeStockNote').value });
            p.stock = actQty;
            e.target.reset();
            closeStockModalBox();
            saveData();
            alert('បានបិទស្តុក និងកែសម្រួលចំនួនស្តុកជាក់ស្តែងរួចរាល់!');
        }

        function openExpenseModal() {
            document.getElementById('finDate').value = todayStr;
            document.getElementById('finAmountKhr').value = '';
            document.getElementById('finAmountUsd').value = '';
            document.getElementById('expenseModal').classList.replace('hidden', 'flex');
        }
        function closeExpenseModal() { document.getElementById('expenseModal').classList.replace('flex', 'hidden'); }
        function syncFinUsdFromKhr() {
            const khr = parseFloat(document.getElementById('finAmountKhr').value);
            document.getElementById('finAmountUsd').value = !isNaN(khr) ? (khr / exchangeRate).toFixed(2) : '';
        }
        function syncFinKhrFromUsd() {
            const usd = parseFloat(document.getElementById('finAmountUsd').value);
            document.getElementById('finAmountKhr').value = !isNaN(usd) ? Math.round((usd * exchangeRate) / 100) * 100 : '';
        }
        function saveFinanceRecord(e) {
            e.preventDefault();
            finances.push({
                id: Date.now(),
                type: document.getElementById('finType').value,
                date: document.getElementById('finDate').value,
                category: document.getElementById('finCategory').value,
                desc: document.getElementById('finDesc').value,
                amountKhr: parseFloat(document.getElementById('finAmountKhr').value) || 0
            });
            e.target.reset();
            closeExpenseModal();
            saveData();
        }

        function openDeleteModal(message, onConfirm) {
            document.getElementById('deleteConfirmMessage').innerText = message;
            pendingDeleteAction = onConfirm;
            document.getElementById('deleteConfirmModal').classList.replace('hidden', 'flex');
        }
        function closeDeleteModal() {
            pendingDeleteAction = null;
            document.getElementById('deleteConfirmModal').classList.replace('flex', 'hidden');
        }
        document.getElementById('btnConfirmDelete').addEventListener('click', function() {
            if (typeof pendingDeleteAction === 'function') pendingDeleteAction();
            closeDeleteModal();
        });
        function askDeleteCustomer(id, name) {
            openDeleteModal(`តើអ្នកពិតជាចង់លុបឈ្មោះភ្ញៀវ «${name}» ចេញពីបញ្ជីមែនទេ?`, () => { customers = customers.filter(c => c.id !== id); saveData(); });
        }
        function askDeleteProduct(id, name) {
            openDeleteModal(`តើអ្នកពិតជាចង់លុបមុខទំនិញ «${name}» ចេញពីស្តុកមែនទេ?`, () => { products = products.filter(p => p.id !== id); saveData(); });
        }
        function askDeleteFinance(id, desc) {
            openDeleteModal(`តើអ្នកពិតជាចង់លុបកំណត់ត្រា «${desc}» នេះមែនទេ?`, () => { finances = finances.filter(f => f.id !== id); saveData(); });
        }
        function askDeleteSale(id, invCode) {
            openDeleteModal(`តើអ្នកពិតជាចង់លុបវិក្កយបត្រ «${invCode}» នេះមែនទេ?`, () => {
                const saleToDelete = sales.find(s => s.id === id);
                if (saleToDelete && saleToDelete.productId) {
                    const p = products.find(x => x.id == saleToDelete.productId);
                    if (p) p.stock = parseFloat(p.stock) + parseFloat(saleToDelete.qty || 1);
                }
                sales = sales.filter(s => s.id !== id);
                saveData();
            });
        }

        function openInvoiceModal(id) {
            const s = sales.find(x => x.id === id);
            const c = customers.find(x => x.id == s.customerId) || { name: 'អតិថិជន', phone: '', location: '', delivery: '' };
            const invCode = `INV-${String(s.id).slice(-6)}`;
            const total = parseFloat(s.amountKhr || 0);
            const paid = parseFloat(s.paidAmountKhr || 0);
            const bal = Math.max(0, total - paid);
            const statusText = bal === 0 ? 'បង់រួចរាល់ (Paid)' : (paid > 0 ? `បង់ខ្លះ (នៅសល់ ${formatKhr(bal)})` : 'នៅជំពាក់ (Unpaid)');

            document.getElementById('invShopContact').innerText = shopSettings.contact || 'ក្រុងបាត់ដំបង, ខេត្តបាត់ដំបង';
            document.getElementById('invCardCode').innerText = invCode;
            document.getElementById('invCardDate').innerText = s.date;
            const custLocText = (s && s.customerLocation) ? s.customerLocation : (c.location || '-');
            document.getElementById('invCardCustName').innerText = c.name;
            document.getElementById('invCardCustPhone').innerText = formatPhoneDisplay(c.phone);
            document.getElementById('invCardCustLocation').innerText = `📍 ទីតាំង៖ ${custLocText}`;
            document.getElementById('invCardDelivery').innerText = c.delivery || '-';

            const badgeEl = document.getElementById('invCardStatusBadge');
            badgeEl.innerText = bal === 0 ? 'PAID' : (paid > 0 ? 'PARTIAL' : 'UNPAID');
            badgeEl.className = `inline-block text-[10px] font-bold px-2 py-0.5 rounded-full mt-0.5 ${bal === 0 ? 'bg-emerald-100 text-emerald-800' : 'bg-rose-100 text-rose-800'}`;

            const invTbody = document.getElementById('invCardItemsTbody');
            const hasMergedDates = Array.isArray(s.mergedOrders) && s.mergedOrders.length > 1;
            if (Array.isArray(s.lineItems) && s.lineItems.length > 0) {
                invTbody.innerHTML = s.lineItems.map(it => {
                    const itemDate = it.orderDate || s.date;
                    const dateTag = hasMergedDates ? `<span class="block text-[10px] font-semibold text-indigo-700">📅 ថ្ងៃទី៖ ${itemDate}${it.invCode ? ' (' + it.invCode + ')' : ''}</span>` : '';
                    return `
                    <tr class="border-b border-slate-100">
                        <td class="py-2 font-semibold text-slate-800">${it.name}${dateTag}</td>
                        <td class="py-2 text-center text-slate-700">${it.qty}</td>
                        <td class="py-2 text-right font-bold text-slate-900">${formatKhr(it.lineTotalKhr)}</td>
                    </tr>
                `}).join('');
            } else {
                invTbody.innerHTML = `
                    <tr class="border-b border-slate-100">
                        <td class="py-2 font-semibold text-slate-800">${s.items}<span class="block text-[10px] font-normal text-slate-400">📅 ${s.date}</span></td>
                        <td class="py-2 text-center text-slate-700">${s.qty || 1}</td>
                        <td class="py-2 text-right font-bold text-slate-900">${formatKhr(total)}</td>
                    </tr>
                `;
            }
            document.getElementById('invCardGrandTotal').innerText = formatKhr(total);
            document.getElementById('invCardPaidAmt').innerText = formatKhr(paid);
            document.getElementById('invCardBalanceAmt').innerText = formatKhr(bal);
            document.getElementById('invCardUsdEquiv').innerText = `≈ ${formatUsdFromKhr(total)} (អត្រា $1 = ${exchangeRate.toLocaleString('en-US')} ៛)`;

            if (customLogo) {
                document.getElementById('invLogoSlot').innerHTML = `<img src="${customLogo}" class="w-full h-full object-cover">`;
            }

            const khqrBox = document.getElementById('invKhqrContainer');
            if (shopSettings.khqr) {
                document.getElementById('invKhqrImg').src = shopSettings.khqr;
                khqrBox.classList.remove('hidden');
            } else {
                khqrBox.classList.add('hidden');
            }

            const nl = String.fromCharCode(10);
            const itemsTextSection = (Array.isArray(s.mergedOrders) && s.mergedOrders.length > 1)
                ? s.mergedOrders.map(o => `• [${o.date}] ${o.items} — ${formatKhr(o.amountKhr)}`).join(nl)
                : `📦 មុខទំនិញ៖ ${s.items} (x${s.qty || 1})`;

            currentInvoiceString = [
                `🧾 វិក្កយបត្របញ្ជាទិញ (${invCode})`,
                `📅 កាលបរិច្ឆេទវិក្កយបត្រ៖ ${s.date}`,
                `-----------------------------------`,
                `👤 អតិថិជន៖ ${c.name}`,
                `📞 លេខទូរស័ព្ទ៖ ${formatPhoneDisplay(c.phone)}`,
                `📍 ទីតាំងភ្ញៀវ៖ ${custLocText}`,
                `🚚 ដឹកជញ្ជូនតាម៖ ${c.delivery || '-'}`,
                `-----------------------------------`,
                itemsTextSection,
                `-----------------------------------`,
                `💰 សរុបទឹកប្រាក់៖ ${formatKhr(total)} (${formatUsdFromKhr(total)})`,
                `💵 បានបង់មុន/រួច៖ ${formatKhr(paid)}${s.paymentMethod ? ' (' + s.paymentMethod + ')' : ''}`,
                `⏳ នៅជំពាក់សល់៖ ${formatKhr(bal)}`,
                `💳 ស្ថានភាព៖ ${statusText}`,
                ...(s.paymentNote ? [`📝 ចំណាំទូទាត់៖ ${s.paymentNote}`] : []),
                `-----------------------------------`,
                `🏪 Kfood 116 - សូមអរគុណសម្រាប់ការគាំទ្រ!`
            ].join(nl);

            document.getElementById('invoicePreviewTextarea').value = currentInvoiceString;
            const directTgLink = getTelegramLink(c.phone, c.telegram);
            const tgBtn = document.getElementById('btnSendTelegram');
            tgBtn.href = directTgLink;
            tgBtn.onclick = function(ev) {
                const textToCopy = document.getElementById('invoicePreviewTextarea').value || currentInvoiceString;
                copyTextReliable(textToCopy);
                if (window.location.protocol === 'content:' || window.location.protocol === 'file:') {
                    ev.preventDefault();
                    window.open(directTgLink, '_blank');
                }
            };
            document.getElementById('tgLinkDisplay').innerText = directTgLink;
            document.getElementById('invoiceModal').classList.replace('hidden', 'flex');
        }

        function onSaleCustomerChange() {
            const custId = document.getElementById('saleCustomerId').value;
            const c = customers.find(x => String(x.id) === String(custId));
            const locInput = document.getElementById('saleCustomerLocation');
            const updateDefaultCb = document.getElementById('updateCustomerDefaultLocation');
            if (locInput) {
                locInput.value = (c && c.location) ? c.location : '';
            }
            if (updateDefaultCb) {
                updateDefaultCb.checked = false;
            }
            checkCustomerQuotaWarning();
            const box = document.getElementById('saleMergeUnpaidBox');
            const sel = document.getElementById('saleAppendTargetSaleId');
            const cb = document.getElementById('saleAppendToUnpaidCheckbox');
            if (!box || !sel || !cb) return;

            const unpaidList = sales.filter(x => String(x.customerId) === String(custId) && getSaleBalanceKhr(x) > 0);
            if (unpaidList.length > 0 && !document.getElementById('editSaleId').value) {
                box.classList.remove('hidden');
                sel.innerHTML = unpaidList.map(x => {
                    const code = `INV-${String(x.id).slice(-6)}`;
                    return `<option value="${x.id}">${code} • ថ្ងៃ ${x.date} • សល់ ${formatKhr(getSaleBalanceKhr(x))}</option>`;
                }).join('');
            } else {
                box.classList.add('hidden');
                cb.checked = false;
                sel.classList.add('hidden');
            }
        }

        function toggleSaleAppendTargetSelect() {
            const cb = document.getElementById('saleAppendToUnpaidCheckbox');
            const sel = document.getElementById('saleAppendTargetSaleId');
            if (!cb || !sel) return;
            sel.classList.toggle('hidden', !cb.checked);
        }

        function openMergeInvoicesModal(preselectCustId, preselectSaleId) {
            const selCust = document.getElementById('mergeCustomerSelect');
            const custIdsWithUnpaid = Array.from(new Set(sales.filter(s => getSaleBalanceKhr(s) > 0).map(s => String(s.customerId))));
            if (custIdsWithUnpaid.length === 0) {
                alert('បច្ចុប្បន្នមិនមានភ្ញៀវណាដែលនៅជំពាក់វិក្កយបត្រទេ។');
                return;
            }
            selCust.innerHTML = custIdsWithUnpaid.map(cid => {
                const c = customers.find(x => String(x.id) === String(cid)) || { name: 'ភ្ញៀវទូទៅ' };
                const cnt = sales.filter(s => String(s.customerId) === String(cid) && getSaleBalanceKhr(s) > 0).length;
                return `<option value="${cid}">${c.name} (${cnt} វិក្កយបត្រជំពាក់)</option>`;
            }).join('');

            if (preselectCustId && custIdsWithUnpaid.includes(String(preselectCustId))) {
                selCust.value = String(preselectCustId);
            }
            populateMergeCandidateList(preselectSaleId);
            document.getElementById('mergeInvoicesModal').classList.replace('hidden', 'flex');
        }

        function closeMergeInvoicesModal() {
            document.getElementById('mergeInvoicesModal').classList.replace('flex', 'hidden');
        }

        function populateMergeCandidateList(preselectSaleId) {
            const cid = document.getElementById('mergeCustomerSelect').value;
            const listEl = document.getElementById('mergeCandidateList');
            const candidates = sales.filter(s => String(s.customerId) === String(cid) && getSaleBalanceKhr(s) > 0);
            listEl.innerHTML = candidates.map((s, idx) => {
                const code = `INV-${String(s.id).slice(-6)}`;
                const checked = preselectSaleId ? (String(s.id) === String(preselectSaleId) || idx === 0) : true;
                return `
                    <label class="flex items-start gap-2.5 p-2.5 rounded-xl border border-slate-200 bg-slate-50 hover:bg-indigo-50/40 cursor-pointer text-xs">
                        <input type="checkbox" value="${s.id}" ${checked ? 'checked' : ''} onchange="recalcMergePreview()" class="merge-inv-cb mt-0.5 w-4 h-4 accent-indigo-600 rounded">
                        <div class="flex-1">
                            <div class="flex justify-between font-bold text-slate-800">
                                <span>${code} • 📅 ${s.date}</span>
                                <span class="text-rose-600">សល់ ${formatKhr(getSaleBalanceKhr(s))}</span>
                            </div>
                            <p class="text-slate-600 mt-0.5">${s.items}</p>
                            <p class="text-[11px] text-slate-400">សរុប ${formatKhr(s.amountKhr)} • បានបង់ ${formatKhr(s.paidAmountKhr || 0)}</p>
                        </div>
                    </label>`;
            }).join('');
            recalcMergePreview();
        }

        function recalcMergePreview() {
            const selectedIds = Array.from(document.querySelectorAll('.merge-inv-cb:checked')).map(cb => String(cb.value));
            const chosen = sales.filter(s => selectedIds.includes(String(s.id)));
            const tot = chosen.reduce((sum, s) => sum + (parseFloat(s.amountKhr) || 0), 0);
            const paid = chosen.reduce((sum, s) => sum + (parseFloat(s.paidAmountKhr) || 0), 0);
            const bal = Math.max(0, tot - paid);
            document.getElementById('mergePreviewTotal').innerText = formatKhr(tot);
            document.getElementById('mergePreviewPaid').innerText = formatKhr(paid);
            document.getElementById('mergePreviewBalance').innerText = formatKhr(bal);
        }

        function confirmMergeSelectedInvoices() {
            const selectedIds = Array.from(document.querySelectorAll('.merge-inv-cb:checked')).map(cb => String(cb.value));
            if (selectedIds.length < 2) {
                alert('សូមជ្រើសរើសវិក្កយបត្រយ៉ាងហោចណាស់ ២ ដើម្បីបញ្ចូលជាវិក្កយបត្រតែមួយ។');
                return;
            }
            const chosen = sales.filter(s => selectedIds.includes(String(s.id)));
            const primary = chosen[0];
            const mergedOrders = [];

            chosen.forEach(s => {
                const code = `INV-${String(s.id).slice(-6)}`;
                if (Array.isArray(s.mergedOrders) && s.mergedOrders.length > 0) {
                    s.mergedOrders.forEach(o => mergedOrders.push({
                        ...o,
                        date: o.date || s.date,
                        invCode: o.invCode || code
                    }));
                } else {
                    const rawItems = (Array.isArray(s.lineItems) && s.lineItems.length > 0)
                        ? s.lineItems
                        : [{ name: s.items, qty: s.qty || 1, lineTotalKhr: parseFloat(s.amountKhr || 0) }];
                    mergedOrders.push({
                        invCode: code,
                        date: s.date,
                        items: s.items,
                        qty: s.qty || 1,
                        amountKhr: parseFloat(s.amountKhr || 0),
                        paidAmountKhr: parseFloat(s.paidAmountKhr || 0),
                        lineItems: rawItems.map(it => ({ ...it, orderDate: it.orderDate || s.date, invCode: it.invCode || code }))
                    });
                }
            });

            const combinedLineItems = mergedOrders.flatMap(o => o.lineItems || []);
            const combinedAmount = mergedOrders.reduce((sum, o) => sum + (parseFloat(o.amountKhr) || 0), 0);
            const combinedPaid = mergedOrders.reduce((sum, o) => sum + (parseFloat(o.paidAmountKhr) || 0), 0);
            const combinedQty = mergedOrders.reduce((sum, o) => sum + (parseFloat(o.qty) || 1), 0);
            const combinedSummary = mergedOrders.map(o => `[${o.date}] ${o.items}`).join(' | ');

            const secondaryIds = new Set(selectedIds.slice(1));
            sales = sales.filter(s => !secondaryIds.has(String(s.id)));

            const pIdx = sales.findIndex(s => String(s.id) === String(primary.id));
            if (pIdx !== -1) {
                sales[pIdx] = {
                    ...sales[pIdx],
                    items: combinedSummary,
                    lineItems: combinedLineItems,
                    mergedOrders: mergedOrders,
                    qty: combinedQty,
                    amountKhr: combinedAmount,
                    paidAmountKhr: combinedPaid,
                    paid: combinedPaid >= combinedAmount ? 'បង់រួច' : 'នៅជំពាក់'
                };
            }

            closeMergeInvoicesModal();
            saveData();
            openInvoiceModal(primary.id);
        }

        function closeInvoiceModal() { document.getElementById('invoiceModal').classList.replace('flex', 'hidden'); }

        function fallbackCopyText(text) {
            try {
                const ta = document.createElement('textarea');
                ta.value = text;
                ta.setAttribute('readonly', '');
                ta.style.position = 'fixed';
                ta.style.top = '0';
                ta.style.left = '0';
                ta.style.opacity = '0.01';
                document.body.appendChild(ta);
                ta.focus();
                ta.select();
                ta.setSelectionRange(0, ta.value.length);
                const ok = document.execCommand('copy');
                document.body.removeChild(ta);
                return ok;
            } catch (e) {
                return false;
            }
        }

        function copyTextReliable(text) {
            const str = String(text || '');
            if (!str) return Promise.resolve(false);
            if (navigator.clipboard && window.isSecureContext && typeof navigator.clipboard.writeText === 'function') {
                return navigator.clipboard.writeText(str).then(() => true).catch(() => fallbackCopyText(str));
            }
            return Promise.resolve(fallbackCopyText(str));
        }

        function copyCurrentInvoice() {
            const textToCopy = document.getElementById('invoicePreviewTextarea').value || currentInvoiceString;
            copyTextReliable(textToCopy).then((copied) => {
                const btn = document.getElementById('btnCopyInv');
                if (copied) {
                    btn.innerHTML = `<span>✅ បានចម្លងវិក្កយបត្ររួចរាល់!</span>`;
                } else {
                    const ta = document.getElementById('invoicePreviewTextarea');
                    ta.closest('details').open = true;
                    ta.focus();
                    ta.select();
                    btn.innerHTML = `<span>⚠️ សូមចុច Copy ពីប្រអប់អត្ថបទ</span>`;
                }
                setTimeout(() => { btn.innerHTML = `<span>📋 ចម្លងវិក្កយបត្រ (Copy Text)</span>`; }, 2500);
            });
        }

        function handleTelegramClick(ev) {
            const textToCopy = document.getElementById('invoicePreviewTextarea').value || currentInvoiceString;
            copyTextReliable(textToCopy);
        }

        function openSettingsModal() {
            document.getElementById('shopContactInput').value = shopSettings.contact || '';
            if (shopSettings.khqr) {
                document.getElementById('khqrPreviewBox').innerHTML = `<img src="${shopSettings.khqr}" class="w-full h-full object-contain">`;
            }
            document.getElementById('supabaseUrlInput').value = cloudConfig.url || '';
            document.getElementById('supabaseKeyInput').value = cloudConfig.key || '';
            updateCloudStatusBadge();
            document.getElementById('settingsModal').classList.replace('hidden', 'flex');
        }
        function closeSettingsModal() { document.getElementById('settingsModal').classList.replace('flex', 'hidden'); }

        function uploadKhqrImage(event) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(e) {
                shopSettings.khqr = e.target.result;
                localStorage.setItem('kfood_shop_settings', JSON.stringify(shopSettings));
                document.getElementById('khqrPreviewBox').innerHTML = `<img src="${shopSettings.khqr}" class="w-full h-full object-contain">`;
                alert('បានបញ្ចូលរូប KHQR រួចរាល់!');
            };
            reader.readAsDataURL(file);
        }

        function removeKhqrImage() {
            shopSettings.khqr = '';
            localStorage.setItem('kfood_shop_settings', JSON.stringify(shopSettings));
            document.getElementById('khqrPreviewBox').innerHTML = 'មិនទាន់មាន';
        }

        function saveShopSettings() {
            shopSettings.contact = document.getElementById('shopContactInput').value.trim();
            localStorage.setItem('kfood_shop_settings', JSON.stringify(shopSettings));
            alert('បានរក្សាទុកព័ត៌មានហាងរួចរាល់!');
        }

        function updateCloudStatusBadge() {
            const badge = document.getElementById('cloudStatusBadge');
            if (cloudConfig.url && cloudConfig.key) {
                badge.innerText = 'Connected Ready';
                badge.className = 'text-[10px] px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-800 font-bold';
            } else {
                badge.innerText = 'Offline Local';
                badge.className = 'text-[10px] px-2 py-0.5 rounded-full bg-slate-200 text-slate-700 font-semibold';
            }
        }

        function saveCloudConfig() {
            cloudConfig.url = document.getElementById('supabaseUrlInput').value.trim().replace(/\/$/, '');
            cloudConfig.key = document.getElementById('supabaseKeyInput').value.trim();
            localStorage.setItem('kfood_cloud_config', JSON.stringify(cloudConfig));
            updateCloudStatusBadge();
            alert('បានរក្សាទុកការភ្ជាប់ Cloud រួចរាល់!');
        }

        async function pushToCloud() {
            const rawUrl = (document.getElementById('supabaseUrlInput')?.value || '').trim().replace(/\/+$/, '');
            const rawKey = (document.getElementById('supabaseKeyInput')?.value || '').trim();
            if (rawUrl) cloudConfig.url = rawUrl;
            if (rawKey) cloudConfig.key = rawKey;
            localStorage.setItem('kfood_cloud_config', JSON.stringify(cloudConfig));
            updateCloudStatusBadge();

            if (!cloudConfig.url || !cloudConfig.key) {
                alert('សូមបញ្ចូល Supabase Project URL និង Anon Public Key ជាមុនសិន!');
                return;
            }
            if (!/^https?:\/\/.+/i.test(cloudConfig.url)) {
                alert('Supabase URL ត្រូវតែចាប់ផ្តើមដោយ https:// ឧទាហរណ៍៖ https://xxxx.supabase.co');
                return;
            }

            const payload = { exchangeRate, stockAlertThreshold, customers, products, sales, stockClosings, finances, customLogo, shopSettings };
            const endpoint = `${cloudConfig.url}/rest/v1/kfood_backups?on_conflict=id`;
            const headers = {
                'apikey': cloudConfig.key,
                'Authorization': `Bearer ${cloudConfig.key}`,
                'Content-Type': 'application/json',
                'Prefer': 'resolution=merge-duplicates,return=minimal'
            };
            const body = JSON.stringify({
                id: 'kfood116_main',
                payload,
                updated_at: new Date().toISOString()
            });

            try {
                const res = await fetch(endpoint, {
                    method: 'POST',
                    headers,
                    body
                });
                if (!res.ok) {
                    const errText = await res.text();
                    throw new Error(`HTTP ${res.status}: ${errText}`);
                }
                alert('⬆️ បានបញ្ជូនទិន្នន័យទាំងអស់ទៅកាន់ Cloud (Supabase) ជោគជ័យ!');
            } catch (err) {
                alert(`មានបញ្ហាក្នុងការបញ្ជូនទៅ Cloud (${err.message || err})។ សូមពិនិត្យ URL, Anon Key, តារាង kfood_backups និងបណ្តាញអ៊ីនធឺណិតឡើងវិញ។`);
            }
        }

        async function pullFromCloud() {
            if (!cloudConfig.url || !cloudConfig.key) { alert('សូមបញ្ចូល Supabase URL និង Key ជាមុនសិន!'); return; }
            try {
                const res = await fetch(`${cloudConfig.url}/rest/v1/kfood_backups?id=eq.kfood116_main&select=payload`, {
                    headers: {
                        'apikey': cloudConfig.key,
                        'Authorization': `Bearer ${cloudConfig.key}`
                    }
                });
                const rows = await res.json();
                if (rows && rows.length > 0 && rows[0].payload) {
                    const data = rows[0].payload;
                    if (data.exchangeRate) exchangeRate = parseFloat(data.exchangeRate);
                    if (data.customers) customers = data.customers;
                    if (data.products) products = data.products;
                    if (data.sales) sales = data.sales;
                    if (data.stockClosings) stockClosings = data.stockClosings;
                    if (data.finances) finances = data.finances;
                    if (data.customLogo) { customLogo = data.customLogo; localStorage.setItem('kfood_logo', customLogo); applyCustomLogo(); }
                    if (data.shopSettings) { shopSettings = data.shopSettings; localStorage.setItem('kfood_shop_settings', JSON.stringify(shopSettings)); }
                    saveData();
                    alert('⬇️ បានទាញយកទិន្នន័យពី Cloud មកប្រើប្រាស់ជោគជ័យ!');
                } else {
                    alert('មិនទាន់មានទិន្នន័យនៅលើ Cloud នៅឡើយទេ!');
                }
            } catch (err) {
                alert('មានបញ្ហាក្នុងការទាញទិន្នន័យពី Cloud។');
            }
        }

        function exportData() {
            const dataStr = "data:text/json;charset=utf-8," + encodeURIComponent(JSON.stringify({ exchangeRate, stockAlertThreshold, customers, products, sales, stockClosings, finances, customLogo, shopSettings }));
            const dlAnchor = document.createElement('a');
            dlAnchor.setAttribute("href", dataStr);
            dlAnchor.setAttribute("download", `Kfood116_Enterprise_Backup_${todayStr}.json`);
            document.body.appendChild(dlAnchor);
            dlAnchor.click();
            dlAnchor.remove();
        }

        function importData(event) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(e) {
                try {
                    const data = JSON.parse(e.target.result);
                    if (data.customers && data.sales) {
                        if (data.exchangeRate) { exchangeRate = parseFloat(data.exchangeRate); document.getElementById('exchangeRateInput').value = exchangeRate; }
                        customers = data.customers;
                        sales = data.sales;
                        if (data.products) products = data.products;
                        if (data.stockClosings) stockClosings = data.stockClosings;
                        if (data.finances) finances = data.finances;
                        if (data.customLogo) { customLogo = data.customLogo; localStorage.setItem('kfood_logo', customLogo); applyCustomLogo(); }
                        if (data.shopSettings) { shopSettings = data.shopSettings; localStorage.setItem('kfood_shop_settings', JSON.stringify(shopSettings)); }
                        saveData();
                        alert('ទាញយកទិន្នន័យចូលបានជោគជ័យ!');
                    }
                } catch (err) { alert('ឯកសារមិនត្រឹមត្រូវ!'); }
            };
            reader.readAsText(file);
        }

        let deferredPrompt = null;
        function generateDefaultPngIcon(size) {
            const canvas = document.createElement('canvas');
            canvas.width = size; canvas.height = size;
            const ctx = canvas.getContext('2d');
            ctx.fillStyle = '#1e3a8a';
            ctx.fillRect(0, 0, size, size);
            ctx.fillStyle = '#facc15';
            ctx.font = `bold ${Math.round(size * 0.25)}px sans-serif`;
            ctx.textAlign = 'center';
            ctx.fillText('Kfood', size / 2, size * 0.42);
            ctx.fillStyle = '#ffffff';
            ctx.font = `bold ${Math.round(size * 0.34)}px sans-serif`;
            ctx.fillText('116', size / 2, size * 0.74);
            return canvas.toDataURL('image/png');
        }

        function setupPwaManifest() {
            const icon192 = customLogo || generateDefaultPngIcon(192);
            const icon512 = customLogo || generateDefaultPngIcon(512);
            const startUrl = (window.location.href && window.location.protocol.startsWith('http')) ? window.location.href : './index.html';
            const manifestObj = {
                name: 'Kfood 116 Enterprise ERP',
                short_name: 'Kfood 116',
                start_url: startUrl,
                scope: './',
                display: 'standalone',
                background_color: '#f8fafc',
                theme_color: '#1e3a8a',
                icons: [
                    { src: icon192, sizes: '192x192', type: 'image/png', purpose: 'any maskable' },
                    { src: icon512, sizes: '512x512', type: 'image/png', purpose: 'any maskable' }
                ]
            };
            const blob = new Blob([JSON.stringify(manifestObj)], { type: 'application/manifest+json' });
            document.getElementById('pwaManifestLink').href = URL.createObjectURL(blob);
        }

        window.addEventListener('beforeinstallprompt', (e) => {
            e.preventDefault();
            deferredPrompt = e;
            document.getElementById('btnInstallPwa').classList.remove('hidden');
        });

        async function triggerPwaInstall() {
            if (!deferredPrompt) {
                alert('ដើម្បីដំឡើងជា App៖ សូមចុចសញ្ញាចុច ៣ (⋮) ខាងលើខាងស្តាំនៃ Chrome រួចរើសយក "Add to Home screen" ឬ "Install app"។');
                return;
            }
            deferredPrompt.prompt();
            const { outcome } = await deferredPrompt.userChoice;
            if (outcome === 'accepted') document.getElementById('btnInstallPwa').classList.add('hidden');
            deferredPrompt = null;
        }

        applyCustomLogo();
        setupPwaManifest();
        refreshAllViews();
    </script>
</body>
</html>
