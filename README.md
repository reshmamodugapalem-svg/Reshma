<!DOCTYPE html>
<html>
<head>

<meta charset="UTF-8">
<title>Student Dropout Predictor</title>

<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

<style>

body{
font-family:Arial;
background:#eef3ff;
display:flex;
justify-content:center;
align-items:center;
flex-direction:column;
padding:40px;
}

.container{
background:white;
padding:30px;
width:450px;
border-radius:10px;
box-shadow:0 5px 20px rgba(0,0,0,0.2);
}

h2{
text-align:center;
}

label{
font-weight:bold;
margin-top:8px;
display:block;
}

input,select{
width:100%;
padding:8px;
margin-top:4px;
border-radius:5px;
border:1px solid #ccc;
}

.checkbox-row{
display:flex;
align-items:center;
gap:10px;
margin-top:10px;
}

.checkbox-row input{
width:auto;
}

button{
width:100%;
padding:12px;
background:#007bff;
color:white;
border:none;
border-radius:5px;
cursor:pointer;
margin-top:15px;
}

button:hover{
background:#0056d2;
}

.result{
margin-top:20px;
padding:15px;
background:#f4f6ff;
border-radius:6px;
}

.meter{
height:25px;
background:#ddd;
border-radius:20px;
margin-top:10px;
}

.meter-fill{
height:100%;
width:0%;
background:red;
border-radius:20px;
}

.dashboard{
margin-top:40px;
width:700px;
}

canvas{
background:white;
padding:15px;
border-radius:10px;
box-shadow:0 5px 15px rgba(0,0,0,0.1);
margin-bottom:30px;
}

</style>

</head>

<body>

<div class="container">

<h2>Student Dropout Predictor</h2>

<label>GPA</label>
<input id="gpa" type="number" step="0.1">

<label>Attendance (%)</label>
<input id="attendance" type="number">

<h3>Behavioral Indicators</h3>

<label>Disciplinary Records</label>
<select id="disciplinary">
<option value="">Select</option>
<option value="yes">Yes</option>
<option value="no">No</option>
</select>

<label>Late Fee Payments</label>
<select id="lateFee">
<option value="">Select</option>
<option value="yes">Yes</option>
<option value="no">No</option>
</select>

<label>Missed Exams</label>
<select id="missedExams">
<option value="">Select</option>
<option value="yes">Yes</option>
<option value="no">No</option>
</select>

<label>Counseling Visits</label>
<select id="counseling">
<option value="">Select</option>
<option value="yes">Yes</option>
<option value="no">No</option>
</select>

<label>Sudden Drop in Grades</label>
<select id="gradeDrop">
<option value="">Select</option>
<option value="yes">Yes</option>
<option value="no">No</option>
</select>

<h3>Financial Indicators</h3>

<label>Family Income</label>
<input id="income" type="number" placeholder="Annual income">

<label>Tuition Fee Payment Status</label>
<select id="tuitionStatus">
<option value="">Select</option>
<option value="paid">Paid</option>
<option value="pending">Pending</option>
</select>

<div class="checkbox-row">
<input type="checkbox" id="scholarship">
<label for="scholarship">Scholarship Status</label>
</div>

<div class="checkbox-row">
<input type="checkbox" id="parttime">
<label for="parttime">Part-Time Job Status</label>
</div>

<button onclick="predict()">Predict Risk</button>

<div class="result" id="result"></div>

<h3>Dropout Risk Meter</h3>

<div class="meter">
<div id="meterFill" class="meter-fill"></div>
</div>

<p id="riskPercent"></p>

</div>


<div class="dashboard">

<h2>Student Analytics Dashboard</h2>

<canvas id="gpaChart"></canvas>
<canvas id="attendanceChart"></canvas>

</div>


<script>

const API_KEY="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";
const baseURL="https://openrouter.ai/api/v1";

let gpaChart;
let attendanceChart;

function calculateRisk(data){

let risk=0;

if(data.gpa < 5) risk+=40;
else if(data.gpa < 7) risk+=20;

if(data.attendance < 60) risk+=30;
else if(data.attendance < 75) risk+=15;

if(data.disciplinary==="yes") risk+=15;
if(data.lateFee==="yes") risk+=10;
if(data.missedExams==="yes") risk+=20;
if(data.gradeDrop==="yes") risk+=20;

if(data.income < 200000) risk+=10;
if(data.tuitionStatus==="pending") risk+=15;

if(risk>100) risk=100;

return risk;

}

async function predict(){

const data={

gpa:parseFloat(document.getElementById("gpa").value),
attendance:parseFloat(document.getElementById("attendance").value),

disciplinary:document.getElementById("disciplinary").value,
lateFee:document.getElementById("lateFee").value,
missedExams:document.getElementById("missedExams").value,
counseling:document.getElementById("counseling").value,
gradeDrop:document.getElementById("gradeDrop").value,

income:parseFloat(document.getElementById("income").value),
tuitionStatus:document.getElementById("tuitionStatus").value,

scholarship:document.getElementById("scholarship").checked,
parttime:document.getElementById("parttime").checked

};

const riskScore=calculateRisk(data);

updateRiskMeter(riskScore);

const prompt=`
Student Data:

GPA: ${data.gpa}
Attendance: ${data.attendance}%
Disciplinary Records: ${data.disciplinary}
Late Fee Payments: ${data.lateFee}
Missed Exams: ${data.missedExams}
Counseling Visits: ${data.counseling}
Sudden Grade Drop: ${data.gradeDrop}
Family Income: ${data.income}
Tuition Status: ${data.tuitionStatus}
Scholarship Status: ${data.scholarship ? "Yes" : "No"}
Part-Time Job: ${data.parttime ? "Yes" : "No"}

Dropout Risk Score: ${riskScore}%

Explain in simple bullet points:

• Risk Level
• Main Reason
• Additional Factors
• Recommended Action
• Support Strategy
`;

try{

const response=await fetch(`${baseURL}/chat/completions`,{

method:"POST",

headers:{
"Content-Type":"application/json",
"Authorization":`Bearer ${API_KEY}`
},

body:JSON.stringify({

model:"openai/gpt-4o-mini",

messages:[
{role:"system",content:"Explain dropout risk simply."},
{role:"user",content:prompt}
]

})

});

const res=await response.json();

let text=res.choices[0].message.content.replace(/\*\*/g,"");

document.getElementById("result").innerHTML =
"<b>Dropout Risk Score:</b> "+riskScore+"%<br><br>"+text.replace(/\n/g,"<br>");

updateCharts(data.gpa,data.attendance);

}catch{

document.getElementById("result").innerHTML="AI connection error";

}

}

function updateRiskMeter(percent){

const meter=document.getElementById("meterFill");
const label=document.getElementById("riskPercent");

meter.style.width=percent+"%";

if(percent>=70) meter.style.background="red";
else if(percent>=40) meter.style.background="orange";
else meter.style.background="green";

label.innerHTML="Risk Score: "+percent+"%";

}

function updateCharts(gpa,attendance){

if(gpaChart) gpaChart.destroy();
if(attendanceChart) attendanceChart.destroy();

const ctx1=document.getElementById("gpaChart");

gpaChart=new Chart(ctx1,{
type:"bar",
data:{
labels:["Student GPA","Safe GPA"],
datasets:[{
label:"GPA Comparison",
data:[gpa,7],
backgroundColor:["blue","gray"]
}]
}
});

const ctx2=document.getElementById("attendanceChart");

attendanceChart=new Chart(ctx2,{
type:"bar",
data:{
labels:["Student Attendance","Required Attendance"],
datasets:[{
label:"Attendance %",
data:[attendance,75],
backgroundColor:["green","gray"]
}]
}
});

}

</script>

</body>
</html>
