function addNote() {
    let subject = document.getElementById("subject").value;

    if (subject === "") {
        alert("Enter subject");
        return;
    }

    let li = document.createElement("li");
    li.textContent = subject + " ";

    // Create delete button
    let btn = document.createElement("button");
    btn.textContent = "Delete";

    btn.onclick = function () {
        li.remove();
    };

    li.appendChild(btn);
    document.getElementById("list").appendChild(li);

    document.getElementById("subject").value = "";
let notes = [];

function addNote() {
    let subject = document.getElementById("subject").value;
    let desc = document.getElementById("desc").value;
    let date = document.getElementById("date").value;
    let category = document.getElementById("category").value;

    if (subject === "") {
        alert("Enter subject");
        return;
    }

    let note = {
        subject,
        desc,
        date,
        category
    };

    notes.push(note);
    displayNotes();
}
}