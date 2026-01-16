# TITLI-Birthday<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TITLI Birthday</title>

    <link rel="stylesheet" href="style.css">

    <link rel="stylesheet"
        href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@600&family=Poppins:wght@400;600&display=swap"
        rel="stylesheet">

    <script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>
</head>

<body>
<div id="wrapper">

    <h1 class="main-title">🎉 Happy Birthday TITLI 🎉</h1>

    <div class="date__of__birth">
        <span></span>
    </div>

    <button id="btn__letter">
        Click Here TITLI 💌
    </button>

    <!-- MAIL BOX -->
    <div class="boxMail">
        <i class="fa-solid fa-xmark close"></i>

        <div class="boxMail-container">
            <h2>🎂💖 Happy Birthday, amar Titli 🦋</h2>

            <p class="text__letter">
                <!-- JS will type text here -->
            </p>
        </div>
    </div>

</div>

<script>
    let datetxt = "1 March";
    let datatxtletter = "Tumi amar jiboner shobcheye shundor upohar. Ami shob shomoy tomar pashe thakte chai. Ei special dine tomake onek onek bhalobasha. Happy Birthday amar Titli 💖🦋";

    let charArrDate = datetxt.split('');
    let charArrLetter = datatxtletter.split('');

    let dateSpan = document.querySelector(".date__of__birth span");
    let letterBox = document.querySelector(".text__letter");

    let i = 0;
    let j = 0;

    // Date typing
    setInterval(() => {
        if (i < charArrDate.length) {
            dateSpan.textContent += charArrDate[i];
            i++;
        }
    }, 150);

    // Open letter
    document.getElementById("btn__letter").onclick = () => {
        document.querySelector(".boxMail").classList.add("active");

        let typing = setInterval(() => {
            if (j < charArrLetter.length) {
                letterBox.textContent += charArrLetter[j];
                j++;
            } else {
                clearInterval(typing);
            }
        }, 50);
    };

    // Close letter
    document.querySelector(".close").onclick = () => {
        document.querySelector(".boxMail").classList.remove("active");
        letterBox.textContent = "";
        j = 0;
    };
</script>

</body>
</html>
