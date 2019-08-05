
### 將Bulk Insert寫好的陣列參數     轉成  OracleParameter 程式碼

#### 1 複製以下html程式碼，並存成html檔案並用chrome開啟

```
<textarea id="inputTA" style="width:500px; height:200px"></textarea>
<br>
<input type="button" value="produce" onclick="doProduce()"></button>
<br>
<textarea id="outputTA" style="width:500px; height:200px"></textarea>


<script>

function doProduce() {
    var inputTA = document.getElementById("inputTA");
    var outputTA = document.getElementById("outputTA");

    var inputText = inputTA.value;

    var lines = inputText.split('\n');
    var i;
    var keys = [];
    for (i = 0; i < lines.length; i++){
        lines[i] = lines[i].trim();
        var words = lines[i].split(' ');
        keys.push(words[1]);
    }

    var output = '';
    for (i = 0; i < keys.length; i++){
        output += 
        'OracleParameter ' + keys[i]+ 's = new OracleParameter();\n' +
        keys[i]+ 's.OracleDbType = OracleDbType.Varchar2;\n' +
        keys[i]+ 's.Value = ' + keys[i] + ';\n' +
        keys[i]+ 's.Size = 8;\n'
        ;
    }

    for (i = 0; i < keys.length; i++){
        output += 
        'cmd.Parameters.Add(' + keys[i]+ 's);\n';
    }

    output += 'cmd.ExecuteNonQuery();';
    

    outputTA.value = output;
}

</script>

```


#### 2 將  陣列參數的程式碼   貼上到上方輸入區

例如

```
string[] LIFT_TAPE_FLOWN_DATE = new string[rowMaxCount];
            string[] LIFT_TAPE_FLIGHT_NO = new string[rowMaxCount];
            string[] LIFT_TAPE_SEGMENT_FROM = new string[rowMaxCount];
            string[] LIFT_TAPE_SEGMENT_TO = new string[rowMaxCount];
.....
```

如圖
![pic1](https://i.imgur.com/22TDrFy.png)


#### 3 按下Produce即產生OracleParameter程式碼在下方   不過DbTypee無法自動偵測先都使用VarChar2  要自行檢查修改  Size也要自行修改為欄位的最大長度


![pic1](https://i.imgur.com/QDlGR8s.png)





