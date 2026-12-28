# Can you beat the invoice bot?

**[Play the game](https://ghsmoura.github.io/beat-the-invoice-bot/)** (English and Portuguese)

![The game: a paper invoice, the bot's answer, and two buttons](preview.png)

A bot has read six invoices, but it makes mistakes. Compare its answer with the paper, then **record it** or **stop and ask**.

## Why I made it

I work in administration for a restaurant group in Porto, and I built a bot to read, rename and record supplier invoices. It is still in testing. The hardest part was not reading the PDFs. It was teaching the bot when to stop.

The game shows three of its rules:

1. **Check the VAT.** If the amounts do not match the VAT on the invoice, stop.
2. **Look for duplicates.** Compare the supplier and the invoice number, not the file name.
3. **One PDF, one invoice.** If a file has more than one invoice number, ask for it to be split.

All suppliers, invoices and amounts in the game are made up. The code of the real bot is not in this repository.

## How it works

One `index.html` file with HTML, CSS and JavaScript, and no libraries. I used AI to help me write the code.

## Em português

Um jogo curto sobre conferir faturas: o robô leu seis, mas ele erra. Lance a resposta dele ou pare e pergunte. Use o botão "Português" no topo da página.
