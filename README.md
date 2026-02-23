<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cougar Card</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        .cougar-red { background-color: #C8102E; }
        .text-cougar-red { color: #C8102E; }
        .card-shadow { box-shadow: 0 4px 10px rgba(0,0,0,0.2); }
        body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; background-color: #f3f4f6; }
    </style>
</head>
<body class="max-w-md mx-auto min-h-screen flex flex-col bg-gray-100">

    <div class="cougar-red p-4 text-white flex items-center justify-between shadow-md">
        <div class="flex items-center gap-4">
            <span class="text-2xl font-light">←</span>
            <h1 class="text-xl font-bold tracking-tight italic">Cougar Card</h1>
        </div>
        <div class="bg-purple-700 rounded-full w-9 h-9 flex items-center justify-center text-xs font-bold border border-white/20">BP</div>
    </div>

    <div class="cougar-red grid grid-cols-3 text-white text-[10px] pb-3 text-center border-t border-red-400/30">
        <div class="flex flex-col items-center pt-2">
            <div class="text-xl mb-1">🐾</div>
            <p class="font-medium uppercase tracking-tighter">Cougar Card</p>
        </div>
        <div class="flex flex-col items-center pt-2">
            <div class="text-xl mb-1">💳</div>
            <p class="font-medium uppercase tracking-tighter">Account Info</p>
        </div>
        <div class="flex flex-col items-center pt-2 opacity-60">
            <div class="text-xl mb-1">🔒</div>
            <p class="font-medium uppercase tracking-tighter">Deactivate</p>
        </div>
    </div>

    <div class="p-5 flex-grow">
        <h2 class="text-cougar-red text-3xl font-black italic mb-5 tracking-tighter">Cougar Card</h2>
        
        <div class="bg-white rounded-xl overflow-hidden card-shadow border border-gray-200">
            <div class="flex">
                <div class="bg-[#58595b] text-white w-10 flex items-center justify-center py-6">
                    <p class="rotate-90 whitespace-nowrap font-bold tracking-[0.2em] text-xs uppercase">STUDENT</p>
                </div>
                
                <div class="flex p-4 gap-5 items-start">
                    <div class="w-28 h-36 bg-gray-200 border border-gray-300 flex flex-col items-center justify-center relative">
                        <span class="text-[10px] text-gray-400 font-bold uppercase">No Image</span>
                        <div class="absolute bottom-1 right-1 text-[8px] text-gray-400">UH</div>
                    </div>
                    
                    <div class="text-[12px] space-y-2 text-gray-800">
                        <div>
                            <p class="font-black uppercase text-[10px]">MyUH#</p>
                            <p class="font-mono text-sm tracking-tight text-gray-600">*******</p>
                        </div>
                        <div>
                            <p class="font-black uppercase text-[10px]">Card#</p>
                            <p class="font-mono text-sm tracking-tight text-gray-600">*********</p>
                        </div>
                        <div class="pt-2">
                            <p class="text-[10px] font-bold text-gray-500 leading-tight italic">Cougar Card Office<br>
                            <span class="text-red-600">(832) 842-CARD</span><br>
                            www.uh.edu/cougarcard</p>
                        </div>
                    </div>
                </div>
            </div>
            <div class="cougar-red text-white text-2xl font-extrabold p-3 px-5 italic tracking-tight">
                BRANDON PELICO
            </div>
        </div>

        <div class="mt-12 text-center text-gray-500">
            <p class="text-xs font-bold uppercase tracking-widest mb-4">Tap for QR code</p>
            <div class="bg-[#58595b] p-4 inline-block rounded-md shadow-inner">
                <div class="w-16 h-16 bg-white flex items-center justify-center rounded-sm">
                   <div class="grid grid-cols-2 gap-1 opacity-20">
                       <div class="w-4 h-4 bg-black"></div><div class="w-4 h-4 bg-black"></div>
                       <div class="w-4 h-4 bg-black"></div><div class="w-4 h-4 bg-black"></div>
                   </div>
                </div>
            </div>
        </div>
    </div>

    <div class="bg-white border-t border-gray-200 grid grid-cols-5 py-3 text-[10px] font-bold text-gray-400">
        <div class="text-yellow-500 flex flex-col items-center">
            <span class="text-xl">🏠</span>Home
        </div>
        <div class="flex flex-col items-center relative">
            <span class="text-xl">✉️</span>Messages
            <span class="absolute top-0 right-3 bg-red-600 text-white rounded-full w-4 h-4 flex items-center justify-center text-[8px]">1</span>
        </div>
        <div class="flex flex-col items-center"><span class="text-xl">🛡️</span>Police</div>
        <div class="flex flex-col items-center"><span class="text-xl">⭐</span>Favs</div>
        <div class="flex flex-col items-center"><span class="text-xl">☰</span>Menu</div>
    </div>

</body>
</html>
