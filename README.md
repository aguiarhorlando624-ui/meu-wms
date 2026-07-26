[index.html (2).txt](https://github.com/user-attachments/files/30393358/index.html.2.txt)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Controle de Recebimentos & Agendamentos</title>
    <link rel="manifest" href="data:application/json,{%22name%22:%22Controle%20de%20Recebimentos%22,%22short_name%22:%22Recebimentos%22,%22start_url%22:%22.%22,%22display%22:%22standalone%22,%22background_color%22:%22%23f8fafc%22,%22theme_color%22:%22%232563eb%22}">
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body class="bg-slate-100 font-sans text-slate-800 pb-12">

    <!-- Header -->
    <header class="bg-blue-700 text-white shadow-md p-4 sticky top-0 z-50">
        <div class="max-w-6xl mx-auto flex justify-between items-center">
            <h1 class="text-xl font-bold flex items-center gap-2">
                <i class="fa-solid font-bold fa-truck-ramp-box"></i> Controle de Recebimentos
            </h1>
            <button onclick="exportarCSV()" class="bg-blue-600 hover:bg-blue-800 text-white text-sm px-3 py-1.5 rounded-lg border border-blue-400 flex items-center gap-1">
                <i class="fa-solid fa-file-csv"></i> Exportar CSV
            </button>
        </div>
    </header>

    <div class="max-w-6xl mx-auto p-4 space-y-6">

        <!-- Métricas -->
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
            <div class="bg-white p-4 rounded-xl shadow-sm border border-slate-200 flex items-center justify-between">
                <div>
                    <p class="text-xs text-slate-500 font-semibold uppercase">Total de Registros</p>
                    <h2 id="total-registros" class="text-2xl font-bold text-slate-800">0</h2>
                </div>
                <div class="p-3 bg-blue-100 text-blue-600 rounded-lg"><i class="fa-solid fa-list-check text-xl"></i></div>
            </div>
            <div class="bg-white p-4 rounded-xl shadow-sm border border-slate-200 flex items-center justify-between">
                <div>
                    <p class="text-xs text-slate-500 font-semibold uppercase">Total de Volumes</p>
                    <h2 id="total-volumes" class="text-2xl font-bold text-slate-800">0</h2>
                </div>
                <div class="p-3 bg-green-100 text-green-600 rounded-lg"><i class="fa-solid fa-boxes-packing text-xl"></i></div>
            </div>
            <div class="bg-white p-4 rounded-xl shadow-sm border border-slate-200 flex items-center justify-between">
                <div>
                    <p class="text-xs text-slate-500 font-semibold uppercase">Agendados / Pendentes</p>
                    <h2 id="total-pendentes" class="text-2xl font-bold text-amber-600">0</h2>
                </div>
                <div class="p-3 bg-amber-100 text-amber-600 rounded-lg"><i class="fa-solid fa-clock text-xl"></i></div>
            </div>
        </div>

        <!-- Form e Listagem -->
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">

            <!-- Formulário -->
            <div class="bg-white p-5 rounded-xl shadow-sm border border-slate-200 lg:col-span-1">
                <h2 class="text-lg font-bold text-slate-800 mb-4 flex items-center gap-2">
                    <i class="fa-solid fa-plus-circle text-blue-600"></i> Novo Registro
                </h2>
                <form id="form-recebimento" class="space-y-3">
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Data</label>
                        <input type="date" id="data" required class="w-full p-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Fornecedor</label>
                        <input type="text" id="fornecedor" placeholder="Ex: COFAP" required class="w-full p-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none">
                    </div>
                    <div class="grid grid-cols-2 gap-2">
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Volumes</label>
                            <input type="number" id="volumes" placeholder="Ex: 10" required class="w-full p-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none">
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Nota Fiscal</label>
                            <input type="text" id="notaFiscal" placeholder="Ex: 570397" required class="w-full p-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none">
                        </div>
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Transportadora</label>
                        <input type="text" id="transportadora" placeholder="Ex: TERMACO" required class="w-full p-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Status</label>
                        <select id="status" class="w-full p-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none">
                            <option value="Recebido/Conferido">Recebido/Conferido</option>
                            <option value="Agendado">Agendado</option>
                            <option value="Pendente">Pendente</option>
                            <option value="Em Trânsito">Em Trânsito</option>
                        </select>
                    </div>
                    <button type="submit" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-semibold py-2.5 rounded-lg shadow-sm transition-all mt-2">
                        Salvar Registro
                    </button>
                </form>
            </div>

            <!-- Tabela de Registros -->
            <div class="bg-white p-5 rounded-xl shadow-sm border border-slate-200 lg:col-span-2 flex flex-col">
                <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-3 mb-4">
                    <h2 class="text-lg font-bold text-slate-800">Historico & Agendamentos</h2>
                    <input type="text" id="busca" oninput="filtrar()" placeholder="Buscar fornecedor, NF..." class="p-2 text-sm border border-slate-300 rounded-lg w-full sm:w-64 outline-none focus:ring-2 focus:ring-blue-500">
                </div>

                <div class="overflow-x-auto flex-1">
                    <table class="w-full text-left text-sm border-collapse">
                        <thead>
                            <tr class="bg-slate-50 border-b border-slate-200 text-slate-600 font-semibold">
                                <th class="p-2">Data</th>
                                <th class="p-2">Fornecedor</th>
                                <th class="p-2">Vol.</th>
                                <th class="p-2">Transp.</th>
                                <th class="p-2">NF</th>
                                <th class="p-2">Status</th>
                                <th class="p-2 text-center">Ações</th>
                            </tr>
                        </thead>
                        <tbody id="tabela-corpo">
                            <!-- Inserido dinamicamente via JS -->
                        </tbody>
                    </table>
                </div>
            </div>

        </div>
    </div>

    <script>
        // Dados Iniciais (Baseados na planilha informada)
        const dadosIniciais = [
            { id: 1, data: "2026-04-20", fornecedor: "COMETA", volumes: 20, transportadora: "LDB", notaFiscal: "26236", status: "Recebido/Conferido" },
            { id: 2, data: "2026-04-20", fornecedor: "COFAP", volumes: 4, transportadora: "TERMACO", notaFiscal: "570397", status: "Recebido/Conferido" },
            { id: 3, data: "2026-04-20", fornecedor: "COFAP", volumes: 311, transportadora: "TERMACO", notaFiscal: "570397", status: "Recebido/Conferido" },
            { id: 4, data: "2026-04-20", fornecedor: "CONTROL FLEX", volumes: 55, transportadora: "TERMACO", notaFiscal: "50880", status: "Recebido/Conferido" },
            { id: 5, data: "2026-04-20", fornecedor: "KSPG", volumes: 9, transportadora: "AVEX LOGISTICA", notaFiscal: "748849", status: "Recebido/Conferido" },
            { id: 6, data: "2026-03-27", fornecedor: "GVS", volumes: 112, transportadora: "GVS TRANSPORTES", notaFiscal: "86608/86946", status: "Recebido/Conferido" },
            { id: 7, data: "2026-03-27", fornecedor: "MAGNETRON", volumes: 1, transportadora: "JAMEF", notaFiscal: "76000", status: "Recebido/Conferido" }
        ];

        let registros = JSON.parse(localStorage.getItem('recebimentos_db')) || dadosIniciais;

        function salvar() {
            localStorage.setItem('recebimentos_db', JSON.stringify(registros));
            renderizar();
        }

        function renderizar(lista = registros) {
            const tbody = document.getElementById('tabela-corpo');
            tbody.innerHTML = '';

            let totalVol = 0;
            let pendentes = 0;

            lista.forEach((item) => {
                totalVol += Number(item.volumes) || 0;
                if(item.status !== 'Recebido/Conferido') pendentes++;

                const tr = document.createElement('tr');
                tr.className = "border-b border-slate-100 hover:bg-slate-50 transition-colors";
                
                const badgeClass = item.status === 'Recebido/Conferido' ? 'bg-green-100 text-green-700' : 'bg-amber-100 text-amber-700';

                tr.innerHTML = `
                    <td class="p-2 font-medium">${formatarData(item.data)}</td>
                    <td class="p-2 font-semibold text-slate-700">${item.fornecedor}</td>
                    <td class="p-2">${item.volumes}</td>
                    <td class="p-2 text-slate-600">${item.transportadora}</td>
                    <td class="p-2 text-slate-600">${item.notaFiscal}</td>
                    <td class="p-2"><span class="px-2 py-0.5 rounded-full text-xs font-semibold ${badgeClass}">${item.status}</span></td>
                    <td class="p-2 text-center">
                        <button onclick="remover(${item.id})" class="text-red-500 hover:text-red-700 p-1"><i class="fa-solid fa-trash"></i></button>
                    </td>
                `;
                tbody.appendChild(tr);
            });

            document.getElementById('total-registros').innerText = registros.length;
            document.getElementById('total-volumes').innerText = totalVol;
            document.getElementById('total-pendentes').innerText = pendentes;
        }

        function formatarData(dataStr) {
            if(!dataStr) return '-';
            const partes = dataStr.split('-');
            return partes.length === 3 ? `${partes[2]}/${partes[1]}/${partes[0]}` : dataStr;
        }

        document.getElementById('form-recebimento').addEventListener('submit', (e) => {
            e.preventDefault();
            const novo = {
                id: Date.now(),
                data: document.getElementById('data').value,
                fornecedor: document.getElementById('fornecedor').value.toUpperCase(),
                volumes: document.getElementById('volumes').value,
                transportadora: document.getElementById('transportadora').value.toUpperCase(),
                notaFiscal: document.getElementById('notaFiscal').value,
                status: document.getElementById('status').value
            };
            registros.unshift(novo);
            salvar();
            e.target.reset();
        });

        function remover(id) {
            if(confirm("Deseja realmente excluir este registro?")) {
                registros = registros.filter(r => r.id !== id);
                salvar();
            }
        }

        function filtrar() {
            const termo = document.getElementById('busca').value.toLowerCase();
            const filtrados = registros.filter(r => 
                r.fornecedor.toLowerCase().includes(termo) ||
                r.notaFiscal.toLowerCase().includes(termo) ||
                r.transportadora.toLowerCase().includes(termo) ||
                r.status.toLowerCase().includes(termo)
            );
            renderizar(filtrados);
        }

        function exportarCSV() {
            let csv = "Data;Fornecedor;Volumes;Transportadora;Nota Fiscal;Status\n";
            registros.forEach(r => {
                csv += `${r.data};${r.fornecedor};${r.volumes};${r.transportadora};${r.notaFiscal};${r.status}\n`;
            });
            const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
            const link = document.createElement("a");
            link.href = URL.createObjectURL(blob);
            link.download = "controle_recebimentos.csv";
            link.click();
        }

        // Definir data de hoje por padrão no input
        document.getElementById('data').valueAsDate = new Date();

        renderizar();
    </script>
</body>
</html>
