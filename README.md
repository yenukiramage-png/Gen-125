
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Gen. 125 Leave Request | WhatsApp App</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter & Noto Sans Sinhala -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Noto+Sans+Sinhala:wght@400;500;600;700&display=swap" rel="stylesheet">
  
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'Noto Sans Sinhala', 'sans-serif'],
          },
          colors: {
            emerald: {
              50: '#ecfdf5',
              100: '#d1fae5',
              500: '#10b981',
              600: '#059669',
              700: '#047857',
            },
            wa: {
              light: '#e7ffdb',
              dark: '#075e54',
              teal: '#128c7e',
              green: '#25d366',
              bg: '#efeae2'
            }
          }
        }
      }
    }
  </script>

  <style>
    body {
      font-family: 'Inter', 'Noto Sans Sinhala', sans-serif;
      background-color: #f1f5f9;
    }

    /* Subtle WhatsApp chat background pattern for live preview */
    .wa-chat-bg {
      background-color: #efeae2;
      background-image: radial-gradient(#d1d5db 0.75px, transparent 0.75px);
      background-size: 16px 16px;
    }

    /* Toast animation */
    @keyframes slideUp {
      from { transform: translate(-50%, 20px); opacity: 0; }
      to { transform: translate(-50%, 0); opacity: 1; }
    }
    .toast-enter {
      animation: slideUp 0.25s ease-out forwards;
    }

    /* Print Styles for Official Gen. 125 Form */
    @media print {
      body * {
        visibility: hidden;
      }
      #print-area, #print-area * {
        visibility: visible;
      }
      #print-area {
        position: absolute;
        left: 0;
        top: 0;
        width: 100%;
        padding: 12mm 15mm;
        background: #ffffff !important;
        color: #000000 !important;
        box-shadow: none !important;
        border: none !important;
      }
      .no-print {
        display: none !important;
      }
      @page {
        size: A4 portrait;
        margin: 10mm;
      }
    }
  </style>
</head>
<body class="text-slate-800 antialiased min-h-screen flex flex-col">

  <!-- Top Navigation Header -->
  <header class="bg-emerald-700 text-white shadow-md sticky top-0 z-30 no-print">
    <div class="max-w-6xl mx-auto px-4 py-3.5 flex items-center justify-between gap-3">
      <div class="flex items-center gap-3 min-w-0">
        <div class="w-10 h-10 rounded-xl bg-white/15 flex items-center justify-center shrink-0">
          <!-- Document + Message Icon -->
          <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"></path>
          </svg>
        </div>
        <div class="min-w-0">
          <h1 id="ui-app-title" class="text-base sm:text-lg font-bold leading-tight truncate">Gen. 125 Leave Request</h1>
          <p id="ui-app-subtitle" class="text-xs text-emerald-100 truncate">Sri Lanka School Staff WhatsApp Form</p>
        </div>
      </div>

      <!-- Language Toggle Pill -->
      <div class="flex items-center bg-emerald-800/70 p-1 rounded-xl shrink-0 border border-emerald-600/50">
        <button type="button" id="btn-lang-en" onclick="setLanguage('en')" class="px-3 py-1.5 text-xs sm:text-sm font-semibold rounded-lg transition-all bg-white text-emerald-800 shadow-sm">
          EN
        </button>
        <button type="button" id="btn-lang-si" onclick="setLanguage('si')" class="px-3 py-1.5 text-xs sm:text-sm font-semibold rounded-lg transition-all text-emerald-100 hover:text-white">
          සිංහල
        </button>
      </div>
    </div>
  </header>

  <!-- Main Content Grid -->
  <main class="max-w-6xl w-full mx-auto px-4 py-6 flex-1 grid grid-cols-1 lg:grid-cols-12 gap-6 no-print">

    <!-- Left Column: Form -->
    <section class="lg:col-span-7 space-y-5">
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-5 sm:p-6">
        <div class="flex flex-wrap items-center justify-between gap-2 pb-4 mb-5 border-b border-slate-100">
          <div>
            <h2 id="ui-form-heading" class="text-lg font-bold text-slate-800">Application for Leave (Gen. 125)</h2>
            <p id="ui-form-desc" class="text-xs text-slate-500 mt-0.5">Fill in your details below to generate the WhatsApp message & printable form.</p>
          </div>
          <button type="button" onclick="clearForm(true)" id="ui-btn-clear" class="text-xs font-medium text-slate-500 hover:text-red-600 px-2.5 py-1.5 rounded-lg hover:bg-red-50 transition-colors">
            Reset Dates & Reason
          </button>
        </div>

        <form id="leave-form" class="space-y-4" onsubmit="return false;">

          <!-- School & Recipient Row -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label for="schoolName" id="lbl-school" class="block text-xs font-semibold text-slate-700 mb-1.5">School / Institution Name</label>
              <input type="text" id="schoolName" placeholder="e.g., Ilma College, Matara"
                class="w-full px-3.5 py-2.5 text-sm rounded-xl border border-slate-300 focus:ring-2 focus:ring-emerald-500 focus:border-emerald-500 outline-none transition">
            </div>
            <div>
              <label for="recipientNumber" id="lbl-recipient" class="block text-xs font-semibold text-slate-700 mb-1.5">Principal / Admin WhatsApp No.</label>
              <div class="relative">
                <span class="absolute left-3.5 top-2.5 text-sm text-slate-400 font-medium">+</span>
                <input type="tel" id="recipientNumber" placeholder="947XXXXXXXX"
                  class="w-full pl-7 pr-3.5 py-2.5 text-sm rounded-xl border border-slate-300 focus:ring-2 focus:ring-emerald-500 focus:border-emerald-500 outline-none transition">
              </div>
              <p id="hint-recipient" class="text-[11px] text-slate-400 mt-1">Include country code (e.g., 94771234567)</p>
            </div>
          </div>

          <!-- Applicant Name & Designation -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label for="applicantName" id="lbl-name" class="block text-xs font-semibold text-slate-700 mb-1.5">Applicant's Full Name</label>
              <input type="text" id="applicantName" placeholder="e.g., K. A. Perera"
                class="w-full px-3.5 py-2.5 text-sm rounded-xl border border-slate-300 focus:ring-2 focus:ring-emerald-500 focus:border-emerald-500 outline-none transition">
            </div>
            <div>
              <label for="designation" id="lbl-designation" class="block text-xs font-semibold text-slate-700 mb-1.5">Designation</label>
              <select id="designation"
                class="w-full px-3.5 py-2.5 text-sm rounded-xl border border-slate-300 bg-white focus:ring-2 focus:ring-emerald-500 focus:border-emerald-500 outline-none transition">
                <option value="Teacher">Teacher</option>
                <option value="Development Officer">Development Officer</option>
                <option value="Deputy Principal">Deputy Principal</option>
                <option value="Principal">Principal</option>
                <option value="Non-Academic Staff">Non-Academic Staff</option>
                <option value="Other">Other</option>
              </select>
              <input type="text" id="designationOther" placeholder="Specify designation..."
                class="hidden mt-2 w-full px-3.5 py-2 text-sm rounded-xl border border-slate-300 focus:ring-2 focus:ring-emerald-500 focus:border-emerald-500 outline-none transition">
            </div>
          </div>

          <!-- Leave Type -->
          <div>
            <label for="leaveType" id="lbl-leave-type" class="block text-xs font-semibold text-slate-700 mb-1.5">Type of Leave Requested</label>
            <select id="leaveType"
              class="w-full px-3.5 py-2.5 text-sm rounded-xl border border-slate-300 bg-white focus:ring-2 focus:ring-emerald-500 focus:border-emerald-500 outline-none transition">
              <option value="Casual Leave">Casual Leave</option>
              <option value="Sick / Medical Leave">Sick / Medical Leave</option>
              <option value="Duty Leave">Duty Leave</option>
              <option value="Half-Pay / No-Pay Leave">Half-Pay / No-Pay Leave</option>
              <option value="Special Leave">Special Leave</option>
            </select>
          </div>

          <!-- Dates Row -->
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3 bg-slate-50 p-3.5 rounded-xl border border-slate-200/80">
            <div>
              <label for="dateFrom" id="lbl-from" class="block text-xs font-semibold text-slate-700 mb-1">Date From</label>
              <input type="date" id="dateFrom"
                class="w-full px-2.5 py-2 text-sm rounded-lg border border-slate-300 bg-white focus:ring-2 focus:ring-emerald-500 outline-none">
            </div>
            <div>
              <label for="dateTo" id="lbl-to" class="block text-xs font-semibold text-slate-700 mb-1">Date To</label>
              <input type="date" id="dateTo"
                class="w-full px-2.5 py-2 text-sm rounded-lg border border-slate-300 bg-white focus:ring-2 focus:ring-emerald-500 outline-none">
            </div>
            <div>
              <label for="numDays" id="lbl-days" class="block text-xs font-semibold text-slate-700 mb-1">No. of Days</label>
              <input type="number" id="numDays" min="0.5" step="0.5" value="1"
                class="w-full px-2.5 py-2 text-sm rounded-lg border border-slate-300 bg-white focus:ring-2 focus:ring-emerald-500 outline-none">
            </div>
            <div>
              <label for="dateResume" id="lbl-resume" class="block text-xs font-semibold text-slate-700 mb-1">Resuming Duties</label>
              <input type="date" id="dateResume"
                class="w-full px-2.5 py-2 text-sm rounded-lg border border-slate-300 bg-white focus:ring-2 focus:ring-emerald-500 outline-none">
            </div>
          </div>

          <!-- Leave Already Taken This Year (Compact Row) -->
          <div>
            <span id="lbl-taken" class="block text-xs font-semibold text-slate-700 mb-1.5">Leave Already Taken This Year (Optional)</span>
            <div class="grid grid-cols-3 gap-3">
              <div class="flex flex-col">
                <label for="takenCasual" id="lbl-taken-casual" class="text-[11px] text-slate-500 mb-1">Casual</label>
                <input type="number" id="takenCasual" min="0" step="0.5" placeholder="0"
                  class="w-full px-3 py-2 text-sm rounded-xl border border-slate-300 focus:ring-2 focus:ring-emerald-500 outline-none">
              </div>
              <div class="flex flex-col">
                <label for="takenSick" id="lbl-taken-sick" class="text-[11px] text-slate-500 mb-1">Sick / Med.</label>
                <input type="number" id="takenSick" min="0" step="0.5" placeholder="0"
                  class="w-full px-3 py-2 text-sm rounded-xl border border-slate-300 focus:ring-2 focus:ring-emerald-500 outline-none">
              </div>
              <div class="flex flex-col">
                <label for="takenDuty" id="lbl-taken-duty" class="text-[11px] text-slate-500 mb-1">Duty</label>
                <input type="number" id="takenDuty" min="0" step="0.5" placeholder="0"
                  class="w-full px-3 py-2 text-sm rounded-xl border border-slate-300 focus:ring-2 focus:ring-emerald-500 outline-none">
              </div>
            </div>
          </div>

          <!-- Reason for Leave -->
          <div>
            <label for="reason" id="lbl-reason" class="block text-xs font-semibold text-slate-700 mb-1.5">Reason for Leave</label>
            <textarea id="reason" rows="2" placeholder="Briefly state the reason for your leave..."
              class="w-full px-3.5 py-2.5 text-sm rounded-xl border border-slate-300 focus:ring-2 focus:ring-emerald-500 focus:border-emerald-500 outline-none transition resize-none"></textarea>
          </div>

          <!-- Covering Arrangements -->
          <div>
            <label for="coveringOfficer" id="lbl-covering" class="block text-xs font-semibold text-slate-700 mb-1.5">Duty / Class Covering Arrangements</label>
            <input type="text" id="coveringOfficer" placeholder="Name of teacher/officer covering duties"
              class="w-full px-3.5 py-2.5 text-sm rounded-xl border border-slate-300 focus:ring-2 focus:ring-emerald-500 focus:border-emerald-500 outline-none transition">
          </div>

          <!-- Contact & Address While on Leave -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label for="contactNo" id="lbl-contact" class="block text-xs font-semibold text-slate-700 mb-1.5">Contact Number while on leave</label>
              <input type="tel" id="contactNo" placeholder="07X XXX XXXX"
                class="w-full px-3.5 py-2.5 text-sm rounded-xl border border-slate-300 focus:ring-2 focus:ring-emerald-500 focus:border-emerald-500 outline-none transition">
            </div>
            <div>
              <label for="leaveAddress" id="lbl-address" class="block text-xs font-semibold text-slate-700 mb-1.5">Address while on leave (Optional)</label>
              <input type="text" id="leaveAddress" placeholder="City / Home address"
                class="w-full px-3.5 py-2.5 text-sm rounded-xl border border-slate-300 focus:ring-2 focus:ring-emerald-500 focus:border-emerald-500 outline-none transition">
            </div>
          </div>

          <!-- Remember My Details Checkbox -->
          <div class="pt-2 flex items-center justify-between border-t border-slate-100">
            <label class="flex items-center gap-2.5 cursor-pointer select-none">
              <input type="checkbox" id="rememberMe" checked
                class="w-4 h-4 rounded text-emerald-600 focus:ring-emerald-500 border-slate-300">
              <span id="lbl-remember" class="text-xs font-medium text-slate-600">Remember my school, name, designation & contact details</span>
            </label>
          </div>

        </form>
      </div>
    </section>

    <!-- Right Column: Live WhatsApp Preview & Actions -->
    <section class="lg:col-span-5 space-y-5">
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden sticky top-20">
        <!-- Preview Header -->
        <div class="bg-wa-dark text-white px-4 py-3 flex items-center justify-between">
          <div class="flex items-center gap-2.5">
            <div class="w-8 h-8 rounded-full bg-emerald-500 flex items-center justify-center text-white font-bold text-sm">
              G
            </div>
            <div>
              <h3 id="ui-preview-title" class="text-sm font-semibold leading-tight">Live WhatsApp Preview</h3>
              <p id="ui-preview-sub" class="text-[11px] text-emerald-200">Formatted Gen. 125 Message</p>
            </div>
          </div>
          <span class="inline-flex items-center px-2 py-0.5 rounded-full text-[10px] font-medium bg-emerald-500/30 text-emerald-100 border border-emerald-400/30">
            Gen. 125
          </span>
        </div>

        <!-- WhatsApp Bubble Container -->
        <div class="wa-chat-bg p-4 min-h-[280px] max-h-[420px] overflow-y-auto">
          <div class="bg-wa-light text-slate-900 rounded-xl rounded-tr-none shadow-sm p-3.5 text-[13px] leading-relaxed whitespace-pre-wrap break-words ml-auto max-w-[95%] border border-emerald-200/60" id="wa-preview-box">
          </div>
          <div class="text-right mt-1.5 mr-1">
            <span id="ui-preview-time" class="text-[10px] text-slate-500 font-medium">Ready to send ✓✓</span>
          </div>
        </div>

        <!-- Action Buttons -->
        <div class="p-4 bg-white border-t border-slate-100 space-y-2.5">
          <!-- Primary: Send via WhatsApp -->
          <button type="button" onclick="sendWhatsApp()"
            class="w-full py-3 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-700 active:scale-[0.99] text-white font-semibold text-sm shadow-sm flex items-center justify-center gap-2 transition-all">
            <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
              <path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.582 2.128 2.182-.573c.978.58 1.911.928 3.145.929 3.178 0 5.767-2.587 5.768-5.766.001-3.187-2.575-5.77-5.764-5.771zm3.392 8.244c-.144.405-.837.774-1.17.824-.299.045-.677.063-1.092-.069-.252-.08-.575-.187-.988-.365-1.739-.751-2.874-2.502-2.961-2.617-.087-.116-.708-.94-.708-1.793s.448-1.273.607-1.446c.159-.173.346-.217.462-.217l.332.006c.106.005.249-.04.39.298.144.347.491 1.2.534 1.287.043.087.072.188.014.304-.058.116-.087.188-.173.289l-.26.304c-.087.086-.177.18-.076.354.101.174.449.741.964 1.201.662.591 1.221.774 1.394.86s.274.072.376-.043c.101-.116.433-.506.549-.68.116-.173.231-.145.39-.087s1.011.477 1.184.564.289.13.332.202c.045.072.045.419-.1.824z"/>
            </svg>
            <span id="ui-btn-wa">Send via WhatsApp</span>
          </button>

          <!-- Secondary Row: Copy & Print -->
          <div class="grid grid-cols-2 gap-2.5">
            <button type="button" onclick="copyMessage()"
              class="py-2.5 px-3 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold text-xs sm:text-sm flex items-center justify-center gap-1.5 transition-colors">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z"></path>
              </svg>
              <span id="ui-btn-copy">Copy Message</span>
            </button>

            <button type="button" onclick="openPrintModal()"
              class="py-2.5 px-3 rounded-xl bg-slate-800 hover:bg-slate-900 text-white font-semibold text-xs sm:text-sm flex items-center justify-center gap-1.5 transition-colors">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z"></path>
              </svg>
              <span id="ui-btn-print">Print Gen. 125</span>
            </button>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- Printable Official Gen. 125 Modal -->
  <div id="print-modal" class="fixed inset-0 z-50 hidden bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4 overflow-y-auto">
    <div class="bg-white rounded-2xl shadow-2xl max-w-3xl w-full my-8 overflow-hidden flex flex-col max-h-[90vh]">
      <!-- Modal Toolbar (hidden when printing) -->
      <div class="px-5 py-3.5 bg-slate-100 border-b border-slate-200 flex items-center justify-between no-print">
        <h3 class="font-bold text-slate-800 text-sm">Official Gen. 125 Preview</h3>
        <div class="flex items-center gap-2">
          <button type="button" onclick="window.print()" class="px-4 py-1.5 rounded-lg bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold flex items-center gap-1.5">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z"></path>
            </svg>
            Print / Save PDF
          </button>
          <button type="button" onclick="closePrintModal()" class="p-1.5 rounded-lg text-slate-500 hover:bg-slate-200 hover:text-slate-800">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
            </svg>
          </button>
        </div>
      </div>

      <!-- Printable A4 Form Content -->
      <div class="p-6 sm:p-10 overflow-y-auto bg-white" id="print-area">
        <div class="text-right text-xs font-bold mb-1">General 125 / පොදු 125</div>
        <div class="text-center border-b-2 border-black pb-3 mb-5">
          <h2 id="p-title" class="text-lg font-bold uppercase tracking-wide">Application for Leave / නිවාඩු ඉල්ලුම් පත්‍රය</h2>
          <p id="p-school" class="text-sm font-semibold mt-1"></p>
        </div>

        <table class="w-full text-sm border-collapse border border-black mb-6">
          <tbody>
            <tr>
              <td class="border border-black p-2.5 font-semibold w-2/5" id="p-lbl-name">1. Name of Applicant</td>
              <td class="border border-black p-2.5" id="p-name"></td>
            </tr>
            <tr>
              <td class="border border-black p-2.5 font-semibold" id="p-lbl-desig">2. Designation</td>
              <td class="border border-black p-2.5" id="p-desig"></td>
            </tr>
            <tr>
              <td class="border border-black p-2.5 font-semibold" id="p-lbl-type">3. Type of Leave Applied For</td>
              <td class="border border-black p-2.5" id="p-type"></td>
            </tr>
            <tr>
              <td class="border border-black p-2.5 font-semibold" id="p-lbl-period">4. Leave Period & No. of Days</td>
              <td class="border border-black p-2.5" id="p-period"></td>
            </tr>
            <tr>
              <td class="border border-black p-2.5 font-semibold" id="p-lbl-resume">5. Date of Resuming Duties</td>
              <td class="border border-black p-2.5" id="p-resume"></td>
            </tr>
            <tr>
              <td class="border border-black p-2.5 font-semibold" id="p-lbl-taken">6. Leave Already Taken This Year</td>
              <td class="border border-black p-2.5" id="p-taken"></td>
            </tr>
            <tr>
              <td class="border border-black p-2.5 font-semibold" id="p-lbl-reason">7. Reason for Leave</td>
              <td class="border border-black p-2.5" id="p-reason"></td>
            </tr>
            <tr>
              <td class="border border-black p-2.5 font-semibold" id="p-lbl-covering">8. Covering Officer / Arrangements</td>
              <td class="border border-black p-2.5" id="p-covering"></td>
            </tr>
            <tr>
              <td class="border border-black p-2.5 font-semibold" id="p-lbl-contact">9. Contact No. & Address while on Leave</td>
              <td class="border border-black p-2.5" id="p-contact"></td>
            </tr>
          </tbody>
        </table>

        <!-- Signatures Grid -->
        <div class="grid grid-cols-2 gap-8 mt-12 pt-4 text-sm">
          <div>
            <div class="border-b border-dotted border-black mb-1 h-8"></div>
            <p class="font-semibold" id="p-sig-applicant">Signature of Applicant</p>
            <p class="text-xs text-slate-600 mt-1" id="p-sig-date">Date: ........................</p>
          </div>
          <div>
            <div class="border-b border-dotted border-black mb-1 h-8"></div>
            <p class="font-semibold" id="p-sig-covering">Signature of Covering Officer</p>
            <p class="text-xs text-slate-600 mt-1" id="p-sig-cov-name">Name: ........................</p>
          </div>
        </div>

        <div class="mt-10 pt-5 border-t border-black text-sm">
          <p class="font-bold mb-3" id="p-approval-title">Decision of Principal / Head of Institution:</p>
          <div class="flex gap-8 mb-8">
            <span id="p-opt-approved">☐ Approved / අනුමතයි</span>
            <span id="p-opt-not">☐ Not Approved / අනුමත නොකෙරේ</span>
          </div>
          <div class="flex justify-between items-end mt-10">
            <div>
              <p class="text-xs">Date / දිනය: ........................</p>
            </div>
            <div class="text-center w-56">
              <div class="border-b border-dotted border-black mb-1 h-8"></div>
              <p class="font-semibold" id="p-sig-principal">Signature of Principal / Official Stamp</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- Toast Notification -->
  <div id="toast" class="fixed bottom-6 left-1/2 -translate-x-1/2 z-50 hidden px-4 py-2.5 rounded-xl bg-slate-900 text-white text-xs sm:text-sm font-medium shadow-lg no-print">
  </div>

  <!-- Footer -->
  <footer class="text-center py-4 text-xs text-slate-400 no-print">
    General 125 (Gen. 125) School Staff Leave Application Helper
  </footer>

  <script>
    // --- Translation Dictionary ---
    const i18n = {
      en: {
        appTitle: "Gen. 125 Leave Request",
        appSubtitle: "Sri Lanka School Staff WhatsApp Form",
        formHeading: "Application for Leave (Gen. 125)",
        formDesc: "Fill in your details below to generate the WhatsApp message & printable form.",
        btnClear: "Reset Dates & Reason",
        lblSchool: "School / Institution Name",
        lblRecipient: "Principal / Admin WhatsApp No.",
        hintRecipient: "Include country code (e.g., 94771234567)",
        lblName: "Applicant's Full Name",
        lblDesignation: "Designation",
        lblLeaveType: "Type of Leave Requested",
        lblFrom: "Date From",
        lblTo: "Date To",
        lblDays: "No. of Days",
        lblResume: "Resuming Duties",
        lblTaken: "Leave Already Taken This Year (Optional)",
        lblTakenCasual: "Casual",
        lblTakenSick: "Sick / Med.",
        lblTakenDuty: "Duty",
        lblReason: "Reason for Leave",
        lblCovering: "Duty / Class Covering Arrangements",
        lblContact: "Contact Number while on leave",
        lblAddress: "Address while on leave (Optional)",
        lblRemember: "Remember my school, name, designation & contact details",
        previewTitle: "Live WhatsApp Preview",
        previewSub: "Formatted Gen. 125 Message",
        btnWa: "Send via WhatsApp",
        btnCopy: "Copy Message",
        btnPrint: "Print Gen. 125",
        toastCopied: "Message copied to clipboard!",
        toastMissingPhone: "Please enter the Principal/Admin WhatsApp number (e.g., 947XXXXXXXX).",
        toastReset: "Dates & reason cleared.",
        designations: {
          "Teacher": "Teacher",
          "Development Officer": "Development Officer",
          "Deputy Principal": "Deputy Principal",
          "Principal": "Principal",
          "Non-Academic Staff": "Non-Academic Staff",
          "Other": "Other"
        },
        leaveTypes: {
          "Casual Leave": "Casual Leave",
          "Sick / Medical Leave": "Sick / Medical Leave",
          "Duty Leave": "Duty Leave",
          "Half-Pay / No-Pay Leave": "Half-Pay / No-Pay Leave",
          "Special Leave": "Special Leave"
        }
      },
      si: {
        appTitle: "පොදු 125 නිවාඩු ඉල්ලුම්පත්‍රය",
        appSubtitle: "පාසල් කාර්ය මණ්ඩල WhatsApp පණිවිඩය",
        formHeading: "නිවාඩු ඉල්ලුම් පත්‍රය (පොදු 125)",
        formDesc: "WhatsApp පණිවිඩය සහ මුද්‍රණය කළ හැකි ආකෘති පත්‍රය සැකසීමට විස්තර පුරවන්න.",
        btnClear: "දින සහ හේතුව මකන්න",
        lblSchool: "පාසලේ / ආයතනයේ නම",
        lblRecipient: "විදුහල්පති / පරිපාලන WhatsApp අංකය",
        hintRecipient: "රටේ කේතය සමඟ ඇතුළත් කරන්න (උදා: 94771234567)",
        lblName: "ඉල්ලුම්කරුගේ සම්පූර්ණ නම",
        lblDesignation: "තනතුර",
        lblLeaveType: "ඉල්ලුම් කරන නිවාඩු වර්ගය",
        lblFrom: "ආරම්භක දිනය",
        lblTo: "අවසන් දිනය",
        lblDays: "දින ගණන",
        lblResume: "නැවත සේවයට වාර්තා කරන දිනය",
        lblTaken: "මෙම වසරේ දැනට ලබාගත් නිවාඩු (අත්‍යවශ්‍ය නොවේ)",
        lblTakenCasual: "අනියම්",
        lblTakenSick: "අසනීප",
        lblTakenDuty: "රාජකාරි",
        lblReason: "නිවාඩු ඉල්ලීමට හේතුව",
        lblCovering: "වැඩ/පන්ති ආවරණය කරන නිලධාරියා / ගුරුභවතා",
        lblContact: "නිවාඩු කාලයේදී සම්බන්ධ කරගත හැකි දුරකථන අංකය",
        lblAddress: "නිවාඩු කාලයේ ලිපිනය (අත්‍යවශ්‍ය නොවේ)",
        lblRemember: "මගේ පාසල, නම, තනතුර සහ දුරකථන අංකය මතක තබා ගන්න",
        previewTitle: "WhatsApp පණිවිඩ පෙරදසුන",
        previewSub: "පොදු 125 ආකෘතිය",
        btnWa: "WhatsApp මගින් යවන්න",
        btnCopy: "පණිවිඩය පිටපත් කරන්න",
        btnPrint: "පොදු 125 මුද්‍රණය කරන්න",
        toastCopied: "පණිවිඩය පිටපත් කරන ලදී!",
        toastMissingPhone: "කරුණාකර විදුහල්පතිගේ WhatsApp අංකය ඇතුළත් කරන්න (උදා: 947XXXXXXXX).",
        toastReset: "දින සහ හේතුව ඉවත් කරන ලදී.",
        designations: {
          "Teacher": "ගුරු",
          "Development Officer": "සංවර්ධන නිලධාරී",
          "Deputy Principal": "නියෝජ්‍ය විදුහල්පති",
          "Principal": "විදුහල්පති",
          "Non-Academic Staff": "අනධ්‍යයන කාර්ය මණ්ඩලය",
          "Other": "වෙනත්"
        },
        leaveTypes: {
          "Casual Leave": "අනියම් නිවාඩු (Casual)",
          "Sick / Medical Leave": "අසනීප / වෛද්‍ය නිවාඩු (Sick)",
          "Duty Leave": "රාජකාරි නිවාඩු (Duty)",
          "Half-Pay / No-Pay Leave": "අඩ වැටුප් / වැටුප් රහිත නිවාඩු",
          "Special Leave": "විශේෂ නිවාඩු (Special)"
        }
      }
    };

    let currentLang = 'en';
    const STORAGE_KEY = 'gen125_staff_details_v1';

    // DOM Elements
    const el = id => document.getElementById(id);
    const fields = [
      'schoolName', 'recipientNumber', 'applicantName', 'designation', 'designationOther',
      'leaveType', 'dateFrom', 'dateTo', 'numDays', 'dateResume',
      'takenCasual', 'takenSick', 'takenDuty', 'reason', 'coveringOfficer',
      'contactNo', 'leaveAddress'
    ];

    // --- Initialize App ---
    function init() {
      // Load saved details from localStorage
      loadSavedDetails();

      // Default Date From to Today if empty
      const today = new Date();
      const todayStr = formatDateInput(today);
      if (!el('dateFrom').value) el('dateFrom').value = todayStr;
      if (!el('dateTo').value) el('dateTo').value = todayStr;
      autoCalculateDates(true);

      // Attach listeners
      fields.forEach(id => {
        el(id).addEventListener('input', () => {
          if (id === 'dateFrom' || id === 'dateTo') {
            autoCalculateDates(false);
          }
          if (id === 'designation') {
            el('designationOther').classList.toggle('hidden', el('designation').value !== 'Other');
          }
          saveDetailsIfChecked();
          updatePreview();
        });
      });

      el('rememberMe').addEventListener('change', () => {
        if (el('rememberMe').checked) {
          saveDetailsIfChecked();
        } else {
          localStorage.removeItem(STORAGE_KEY);
        }
      });

      setLanguage('en');
    }

    function formatDateInput(dateObj) {
      const y = dateObj.getFullYear();
      const m = String(dateObj.getMonth() + 1).padStart(2, '0');
      const d = String(dateObj.getDate()).padStart(2, '0');
      return `${y}-${m}-${d}`;
    }

    function autoCalculateDates(forceResume) {
      const fromVal = el('dateFrom').value;
      const toVal = el('dateTo').value;
      if (!fromVal) return;

      const fromDate = new Date(fromVal + 'T00:00:00');
      let toDate = toVal ? new Date(toVal + 'T00:00:00') : new Date(fromDate);

      // Ensure Date To is not before Date From
      if (toDate < fromDate) {
        toDate = new Date(fromDate);
        el('dateTo').value = formatDateInput(toDate);
      }

      // Calculate difference in days inclusive
      const diffTime = toDate.getTime() - fromDate.getTime();
      const diffDays = Math.floor(diffTime / (1000 * 60 * 60 * 24)) + 1;
      el('numDays').value = diffDays;

      // Auto-suggest next day as Date of Resuming Duties
      const resumeDate = new Date(toDate);
      resumeDate.setDate(resumeDate.getDate() + 1);
      if (forceResume || !el('dateResume').value || new Date(el('dateResume').value + 'T00:00:00') <= toDate) {
        el('dateResume').value = formatDateInput(resumeDate);
      }
    }

    // --- Language Toggle ---
    function setLanguage(lang) {
      currentLang = lang;
      const t = i18n[lang];

      // Toggle buttons style
      const btnEn = el('btn-lang-en');
      const btnSi = el('btn-lang-si');
      if (lang === 'en') {
        btnEn.className = "px-3 py-1.5 text-xs sm:text-sm font-semibold rounded-lg transition-all bg-white text-emerald-800 shadow-sm";
        btnSi.className = "px-3 py-1.5 text-xs sm:text-sm font-semibold rounded-lg transition-all text-emerald-100 hover:text-white";
      } else {
        btnSi.className = "px-3 py-1.5 text-xs sm:text-sm font-semibold rounded-lg transition-all bg-white text-emerald-800 shadow-sm";
        btnEn.className = "px-3 py-1.5 text-xs sm:text-sm font-semibold rounded-lg transition-all text-emerald-100 hover:text-white";
      }

      // Update UI labels
      el('ui-app-title').textContent = t.appTitle;
      el('ui-app-subtitle').textContent = t.appSubtitle;
      el('ui-form-heading').textContent = t.formHeading;
      el('ui-form-desc').textContent = t.formDesc;
      el('ui-btn-clear').textContent = t.btnClear;
      el('lbl-school').textContent = t.lblSchool;
      el('lbl-recipient').textContent = t.lblRecipient;
      el('hint-recipient').textContent = t.hintRecipient;
      el('lbl-name').textContent = t.lblName;
      el('lbl-designation').textContent = t.lblDesignation;
      el('lbl-leave-type').textContent = t.lblLeaveType;
      el('lbl-from').textContent = t.lblFrom;
      el('lbl-to').textContent = t.lblTo;
      el('lbl-days').textContent = t.lblDays;
      el('lbl-resume').textContent = t.lblResume;
      el('lbl-taken').textContent = t.lblTaken;
      el('lbl-taken-casual').textContent = t.lblTakenCasual;
      el('lbl-taken-sick').textContent = t.lblTakenSick;
      el('lbl-taken-duty').textContent = t.lblTakenDuty;
      el('lbl-reason').textContent = t.lblReason;
      el('lbl-covering').textContent = t.lblCovering;
      el('lbl-contact').textContent = t.lblContact;
      el('lbl-address').textContent = t.lblAddress;
      el('lbl-remember').textContent = t.lblRemember;
      el('ui-preview-title').textContent = t.previewTitle;
      el('ui-preview-sub').textContent = t.previewSub;
      el('ui-btn-wa').textContent = t.btnWa;
      el('ui-btn-copy').textContent = t.btnCopy;
      el('ui-btn-print').textContent = t.btnPrint;

      // Update dropdown option display text
      Array.from(el('designation').options).forEach(opt => {
        if (t.designations[opt.value]) opt.textContent = t.designations[opt.value];
      });
      Array.from(el('leaveType').options).forEach(opt => {
        if (t.leaveTypes[opt.value]) opt.textContent = t.leaveTypes[opt.value];
      });

      updatePreview();
    }

    // --- Gather Form Data ---
    function getFormData() {
      const t = i18n[currentLang];
      const desigVal = el('designation').value;
      const desigText = desigVal === 'Other'
        ? (el('designationOther').value.trim() || t.designations['Other'])
        : (t.designations[desigVal] || desigVal);

      const leaveVal = el('leaveType').value;
      const leaveText = t.leaveTypes[leaveVal] || leaveVal;

      return {
        schoolName: el('schoolName').value.trim() || '-',
        recipientNumber: el('recipientNumber').value.replace(/\D/g, ''),
        applicantName: el('applicantName').value.trim() || '-',
        designation: desigText,
        leaveType: leaveText,
        dateFrom: el('dateFrom').value || '-',
        dateTo: el('dateTo').value || '-',
        numDays: el('numDays').value || '-',
        dateResume: el('dateResume').value || '-',
        takenCasual: el('takenCasual').value.trim(),
        takenSick: el('takenSick').value.trim(),
        takenDuty: el('takenDuty').value.trim(),
        reason: el('reason').value.trim() || '-',
        coveringOfficer: el('coveringOfficer').value.trim() || '-',
        contactNo: el('contactNo').value.trim() || '-',
        leaveAddress: el('leaveAddress').value.trim()
      };
    }

    // --- Build Formatted WhatsApp Message ---
    function buildMessage() {
      const d = getFormData();
      const hasTaken = d.takenCasual !== '' || d.takenSick !== '' || d.takenDuty !== '';

      if (currentLang === 'si') {
        let takenLine = hasTaken
          ? `\n*මෙම වසරේ ලබාගත් නිවාඩු:* අනියම්: ${d.takenCasual || 0} | අසනීප: ${d.takenSick || 0} | රාජකාරි: ${d.takenDuty || 0}`
          : '';
        let addrLine = d.leaveAddress ? `\n*නිවාඩු කාලයේ ලිපිනය:* ${d.leaveAddress}` : '';

        return `*නිවාඩු ඉල්ලුම් පත්‍රය (පොදු 125)*
*පාසල:* ${d.schoolName}

*විදුහල්පතිතුමා/තුමිය වෙත,*

*නම:* ${d.applicantName}
*තනතුර:* ${d.designation}
*නිවාඩු වර්ගය:* ${d.leaveType}
*කාලසීමාව:* ${d.dateFrom} සිට ${d.dateTo} දක්වා (දින ${d.numDays})
*නැවත සේවයට වාර්තා කරන දිනය:* ${d.dateResume}${takenLine}

*හේතුව:* ${d.reason}
*වැඩ ආවරණය:* ${d.coveringOfficer}
*දුරකථන අංකය:* ${d.contactNo}${addrLine}

කරුණාකර මාගේ නිවාඩුව අනුමත කර දෙන මෙන් කාරුණිකව ඉල්ලා සිටිමි.
ස්තූතියි!`;
      }

      // English Format
      let takenLine = hasTaken
        ? `\n*Leave Taken This Year:* Casual: ${d.takenCasual || 0} | Sick: ${d.takenSick || 0} | Duty: ${d.takenDuty || 0}`
        : '';
      let addrLine = d.leaveAddress ? `\n*Address:* ${d.leaveAddress}` : '';

      return `*LEAVE APPLICATION (Gen. 125)*
*School:* ${d.schoolName}

*To the Principal,*

*Name:* ${d.applicantName}
*Designation:* ${d.designation}
*Leave Type:* ${d.leaveType}
*Period:* ${d.dateFrom} to ${d.dateTo} (${d.numDays} day(s))
*Resuming Duties:* ${d.dateResume}${takenLine}

*Reason:* ${d.reason}
*Covering Arrangements:* ${d.coveringOfficer}
*Contact No.:* ${d.contactNo}${addrLine}

Kindly approve my leave request.
Thank you.`;
    }

    function updatePreview() {
      el('wa-preview-box').textContent = buildMessage();
    }

    // --- Actions ---
    function sendWhatsApp() {
      const phone = el('recipientNumber').value.replace(/\D/g, '');
      const message = buildMessage();
      const encoded = encodeURIComponent(message);

      if (!phone) {
        showToast(i18n[currentLang].toastMissingPhone);
        el('recipientNumber').focus();
        return;
      }

      const url = `https://wa.me/${phone}?text=${encoded}`;
      window.open(url, '_blank', 'noopener,noreferrer');
    }

    function copyMessage() {
      const text = buildMessage();
      const temp = document.createElement('textarea');
      temp.value = text;
      temp.style.position = 'fixed';
      temp.style.opacity = '0';
      document.body.appendChild(temp);
      temp.select();
      try {
        document.execCommand('copy');
        showToast(i18n[currentLang].toastCopied);
      } catch (err) {
        showToast("Could not copy automatically.");
      }
      document.body.removeChild(temp);
    }

    function showToast(msg) {
      const toast = el('toast');
      toast.textContent = msg;
      toast.classList.remove('hidden', 'toast-enter');
      void toast.offsetWidth; // trigger reflow
      toast.classList.add('toast-enter');
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => {
        toast.classList.add('hidden');
      }, 2800);
    }

    // --- Print Modal ---
    function openPrintModal() {
      const d = getFormData();
      const hasTaken = d.takenCasual !== '' || d.takenSick !== '' || d.takenDuty !== '';
      const takenStr = hasTaken
        ? `Casual / අනියම්: ${d.takenCasual || 0}  |  Sick / අසනීප: ${d.takenSick || 0}  |  Duty / රාජකාරි: ${d.takenDuty || 0}`
        : '-';
      const contactStr = d.leaveAddress ? `${d.contactNo}  |  ${d.leaveAddress}` : d.contactNo;

      el('p-school').textContent = d.schoolName;
      el('p-name').textContent = d.applicantName;
      el('p-desig').textContent = d.designation;
      el('p-type').textContent = d.leaveType;
      el('p-period').textContent = `${d.dateFrom}  to  ${d.dateTo}  (${d.numDays} day/s)`;
      el('p-resume').textContent = d.dateResume;
      el('p-taken').textContent = takenStr;
      el('p-reason').textContent = d.reason;
      el('p-covering').textContent = d.coveringOfficer;
      el('p-contact').textContent = contactStr;
      el('p-sig-date').textContent = `Date / දිනය: ${new Date().toISOString().split('T')[0]}`;
      el('p-sig-cov-name').textContent = `Name / නම: ${d.coveringOfficer !== '-' ? d.coveringOfficer : '........................'}`;

      el('print-modal').classList.remove('hidden');
    }

    function closePrintModal() {
      el('print-modal').classList.add('hidden');
    }

    // --- LocalStorage Persistence ---
    function saveDetailsIfChecked() {
      if (!el('rememberMe').checked) return;
      const data = {
        schoolName: el('schoolName').value,
        recipientNumber: el('recipientNumber').value,
        applicantName: el('applicantName').value,
        designation: el('designation').value,
        designationOther: el('designationOther').value,
        contactNo: el('contactNo').value
      };
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
      } catch (e) {}
    }

    function loadSavedDetails() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return;
        const data = JSON.parse(raw);
        if (data.schoolName) el('schoolName').value = data.schoolName;
        if (data.recipientNumber) el('recipientNumber').value = data.recipientNumber;
        if (data.applicantName) el('applicantName').value = data.applicantName;
        if (data.designation) {
          el('designation').value = data.designation;
          if (data.designation === 'Other') {
            el('designationOther').classList.remove('hidden');
            el('designationOther').value = data.designationOther || '';
          }
        }
        if (data.contactNo) el('contactNo').value = data.contactNo;
      } catch (e) {}
    }

    function clearForm(keepSaved) {
      const todayStr = formatDateInput(new Date());
      el('dateFrom').value = todayStr;
      el('dateTo').value = todayStr;
      el('reason').value = '';
      el('coveringOfficer').value = '';
      el('takenCasual').value = '';
      el('takenSick').value = '';
      el('takenDuty').value = '';
      el('leaveAddress').value = '';
      autoCalculateDates(true);
      updatePreview();
      showToast(i18n[currentLang].toastReset);
    }

    // Boot
    window.addEventListener('DOMContentLoaded', init);
  </script>
</body>
</html>
```