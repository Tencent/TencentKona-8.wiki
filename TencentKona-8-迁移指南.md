<html>
  <head>
      <meta http-equiv="Content-Type" content="text/html; charset=utf-8">
      <meta name="generator" content="PhpSpreadsheet, https://github.com/PHPOffice/PhpSpreadsheet">
      <meta name="author" content="Microsoft Office User" />
  <body>
    <table border="0" cellpadding="0" cellspacing="0" id="sheet0" class="sheet0 gridlines">
        <col class="col0">
        <col class="col1">
        <col class="col2">
        <col class="col3">
        <tbody>
          <tr class="row0">
            <td align="center" class="column0 style1 s style2" colspan="3"><span style="color:#000000; font-family:'Arial'; font-size:26pt">Tencent KonaJDK 8 特性与迁移指引</span></td>
            <td class="column3 style18 null"></td>
          </tr>
          <tr class="row1">
            <td class="column0 style3 null"></td>
            <td class="column1 style4 s"><span style="font-weight:bold; color:#000000; font-family:'Arial'; font-size:16pt"> </span></td>
            <td class="column2 style5 s">KonaJDK 8</td>
            <td class="column3 style18 null"></td>
          </tr>
          <tr class="row2">
            <td class="column0 style6 s">更新策略</td>
            <td class="column1 style7 s"><span style="color:#000000; font-family:'Arial'; font-size:14pt">定期更新</span></td>
            <td class="column2 style7 s"><span style="color:#000000; font-family:'Arial'; font-size:14pt">定期更新(3个月，高级别安全漏洞即时更新)</span></td>
            <td class="column3 style18 null"></td>
          </tr>
          <tr class="row3">
            <td class="column0 style8 s style10" rowspan="9">组件与替代建议</td>
            <td class="column1 style9 s">Java Web Start</td>
            <td class="column2 style9 s">可单独安装IcedTea-Web</td>
            <td class="column3 style18 null"></td>
          </tr>
          <tr class="row4">
            <td class="column1 style9 s">JavaFX</td>
            <td class="column2 style7 s"><span style="color:#000000; font-family:'Arial'; font-size:14pt">可单独单独安装OpenJFX</span></td>
            <td class="column3 style18 null"></td>
          </tr>
          <tr class="row5">
            <td class="column1 style7 s"><span style="color:#000000; font-family:'Arial'; font-size:14pt">T2K font rendering engine</span></td>
            <td class="column2 style7 s"><span style="color:#000000; font-family:'Arial'; font-size:14pt">KonaJDK内置FreeType</span></td>
            <td class="column3 style18 null"></td>
          </tr>
          <tr class="row6">
            <td class="column1 style9 s">Ductus 2D renderer</td>
            <td class="column2 style9 s">KonaJDK内置Pisces</td>
            <td class="column3 style18 null"></td>
          </tr>
          <tr class="row7">
            <td class="column1 style9 s">Kodac Color Matching System (KCMS) library</td>
            <td class="column2 style9 s">KonaJDK内置LCMS</td>
            <td class="column3 style18 null"></td>
          </tr>
          <tr class="row8">
            <td class="column1 style9 s">SNMP</td>
            <td class="column2 style7 s"><span style="color:#000000; font-family:'Arial'; font-size:14pt">可单独安装SNMP4J</span></td>
            <td class="column3 style18 null"></td>
          </tr>
          <tr class="row9">
            <td class="column1 style9 s">Sound drivers</td>
            <td class="column2 style7 s"><span style="color:#000000; font-family:'Arial'; font-size:14pt">可单独安装 Windows sound driver</span></td>
            <td class="column3 style18 null"></td>
          </tr>
          <tr class="row10">
            <td class="column1 style9 s">Java Flight Recorder (JFR)</td>
            <td class="column2 style9 s">KonaJDK内置稳定高效JFR</td>
            <td class="column3 style18 null"></td>
          </tr>
          <tr class="row11">
            <td class="column1 style9 s">Java Mission Control (JMC)</td>
            <td class="column2 style9 s">可单独安装 JDK Misson Control</td>
            <td class="column3 style18 null"></td>
          </tr>
          <tr class="row12">
            <td class="column0 style8 s style10" rowspan="3">JVM核心与分析工具</td>
            <td class="column1 style11 s style14" rowspan="2"><span style="color:#000000; font-family:'Arial'; font-size:14pt">GC - （PS，CMS，G1等算法）</span></td>
            <td class="column2 style12 s"><span style="color:#000000; font-family:'Arial'; font-size:14pt">GC线程调度优化（默认开启）：GC并行线程通过Work Stealing进行负载均衡，减少GC停顿时间。</span></td>
            <td class="column3 style18 null"></td>
          </tr>
          <tr class="row13">
            <td class="column2 style12 s"><span style="color:#000000; font-family:'Arial'; font-size:14pt">物理内存释放优化（-XX:+FreeHeapPhysicalMemory开启）</span></td>
            <td class="column3 style18 null"></td>
          </tr>
          <tr class="row14">
            <td class="column1 style9 s">JDK工具</td>
            <td class="column2 style7 s"><span style="color:#000000; font-family:'Arial'; font-size:14pt">jstack，jmap等工具优化</span></td>
            <td class="column3 style18 null"></td>
          </tr>
          <tr class="row15">
            <td class="column0 style15 s">JDK 基础库</td>
            <td class="column1 style16 s">基本密码算法</td>
            <td class="column2 style17 s"><span style="color:#000000; font-family:'Arial'; font-size:14pt">内置JCA国密算法sm2/sm3/sm4支持，在KonaJDK中的API符合JCE CipherAPI的标准</span></td>
            <td class="column3 style18 null"></td>
          </tr>
        </tbody>
    </table>
  </body>
</html>