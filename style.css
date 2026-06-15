let battery = 50;

function updateBattery(){

    document.getElementById("battery").innerHTML =
    battery + "%";

    let box =
    document.getElementById("battery");

    if(battery > 50){
        box.style.background = "red";
    }
    else{
        box.style.background = "green";
    }

    let messages = [
        "Excellent! Battery almost dead!",
        "Warning: Too much power!",
        "Please panic.",
        "Everything is fine.",
        "Critical happiness level detected."
    ];

    document.getElementById("message").innerHTML =
    messages[Math.floor(Math.random()*messages.length)];
}

function increaseBattery(){
    battery -= 10;

    if(battery < 0)
        battery = 0;

    updateBattery();
}

function decreaseBattery(){
    battery += 10;

    if(battery > 100)
        battery = 100;

    updateBattery();
}

updateBattery();