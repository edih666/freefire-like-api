const express = require("express");

const app = express();
app.use(express.json());

app.get("/", (req, res) => {
  res.send("API Free Fire funcionando!");
});

app.get("/likes/:id", (req, res) => {
  const id = req.params.id;

  if (!/^\d+$/.test(id)) {
    return res.status(400).json({
      erro: "ID inválido"
    });
  }

  res.json({
    status: "sucesso",
    uid: id,
    mensagem: "Teste recebido. Nenhum like real foi enviado."
  });
});

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
  console.log("API iniciada na porta " + PORT);
});
