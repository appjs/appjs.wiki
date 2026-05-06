// ===============================
// 🚀 SISTEMA ESCOLAR + GERADOR PDF (TUDO EM 1 ARQUIVO)
// ===============================

import express from "express";
import PDFDocument from "pdfkit";

const app = express();
app.use(express.json());

// ===============================
// 🌐 FRONTEND EMBUTIDO
// ===============================
app.get("/", (req, res) => {
    res.send(`
        <html>
        <head>
            <title>Gerador Escolar</title>
        </head>
        <body style="font-family: Arial; text-align: center; margin-top: 50px;">
            
            <h2>📄 Gerar Boletim Escolar</h2>

            <input id="aluno" placeholder="Nome do aluno"><br><br>
            <input id="turma" placeholder="Turma"><br><br>

            <button onclick="gerarPDF()">Gerar PDF</button>

            <script>
                async function gerarPDF() {
                    const aluno = document.getElementById("aluno").value;
                    const turma = document.getElementById("turma").value;

                    const response = await fetch("/api/pdf", {
                        method: "POST",
                        headers: {
                            "Content-Type": "application/json"
                        },
                        body: JSON.stringify({
                            aluno,
                            turma,
                            notas: [
                                { disciplina: "Matemática", nota: 8 },
                                { disciplina: "Português", nota: 9 },
                                { disciplina: "História", nota: 7 }
                            ]
                        })
                    });

                    const blob = await response.blob();
                    const url = URL.createObjectURL(blob);

                    const a = document.createElement("a");
                    a.href = url;
                    a.download = "boletim.pdf";
                    a.click();
                }
            </script>

        </body>
        </html>
    `);
});

// ===============================
// 📄 API GERAR PDF
// ===============================
app.post("/api/pdf", (req, res) => {
    try {
        const { aluno, turma, notas } = req.body;

        const doc = new PDFDocument();

        res.setHeader("Content-Type", "application/pdf");
        res.setHeader("Content-Disposition", "attachment; filename=boletim.pdf");

        doc.pipe(res);

        // Título
        doc.fontSize(18).text("BOLETIM ESCOLAR", { align: "center" });
        doc.moveDown();

        // Dados
        doc.fontSize(12).text("Aluno: " + aluno);
        doc.text("Turma: " + turma);
        doc.moveDown();

        doc.text("Notas:");
        doc.moveDown();

        notas.forEach(n => {
            doc.text(n.disciplina + ": " + n.nota);
        });

        doc.end();

    } catch (error) {
        res.status(500).send("Erro ao gerar PDF");
    }
});

// ===============================
// ▶️ INICIAR SERVIDOR
// ===============================
app.listen(3000, () => {
    console.log("🚀 Sistema rodando em: http://localhost:3000");
});