
BOTON FACTURA
FACTURA abrir=new FACTURA();
        abrir.setVisible(true);
        dispose();
BOTON INVENTARIO
INVENTARIO abrir=new INVENTARIO();
        abrir.setVisible(true);
        dispose();
BOTON SALIR
JOptionPane.showMessageDialog(null, "      ADIOS"+"\n      HASTA LUEGO");
        System.exit(0);

 
BOTON GUARDAR
CONEXION cc=new CONEXION();
        try{
            cc.Connection();
        }catch (Exception ex){
        }
        String nombre, ex, costo, proveedor;
        String sql="";
        nombre=TXTNOMBRE.getText();
        ex=TXTEXISTENCIAS.getText();
        costo=TXTCOSTO.getText();
        proveedor=TXTPROVEEDOR.getText();
        sql="INSERT INTO producto (NOMBRE, EXISTENCIAS, COSTO, PROVEEDOR) VALUES (?,?,?,?)";
        try{
            PreparedStatement pst=cc. cnx.prepareStatement(sql);
            pst.setString(1,nombre);
            pst.setString(2,ex);
            pst.setString(3,costo);
            pst.setString(4,proveedor);
            pst.executeUpdate();
            mostrartabla();
            Limpiar();
            JOptionPane.showMessageDialog(null, "NUEVO PRODUCTO REGISTRADO");
        }catch (Exception e){
            JOptionPane.showMessageDialog(null, "PRODUCTO NO REGISTRADO");        
}
BOTON ELIMINAR
int fila=TABLA.getSelectedRow();
        String valor=TABLA.getValueAt(fila,0).toString();
        if(fila>=0){
            try{
                PreparedStatement pps=cn.prepareStatement("DELETE FROM producto WHERE CODIGO='"+valor+"'");
                pps.executeUpdate();
                JOptionPane.showMessageDialog(null, "REGISTRO ELIMINADO");
                mostrartabla();
            }catch (Exception ex){
                JOptionPane.showMessageDialog(null, "SELECIONE UNA FILA");
            }
        }
BOTON ACTUALIZAR
try{
            PreparedStatement stm=cn.prepareStatement("UPDATE  producto SET NOMBRE='"+TXTNOMBRE.getText()+
                "', EXISTENCIAS= '"+TXTEXISTENCIAS.getText()+ "', COSTO= '"+TXTCOSTO.getText()
                +"', PROVEEDOR='"+TXTPROVEEDOR.getText()+"'WHERE CODIGO=' "+BUSCAR.getText()+"'");
            stm.executeUpdate();
            JOptionPane.showMessageDialog(null, "DATOS ACTUALIZADOS");
            mostrartabla();
            Limpiar();
        }catch (Exception ex){
            JOptionPane.showMessageDialog(null, "DATOS NO ACTUALIZADOS");
        }
BOTON MODIFICAR 
int fila= TABLA.getSelectedRow();
        if(fila>=0){
            BUSCAR.setText(TABLA.getValueAt(fila,0).toString());
            TXTNOMBRE.setText(TABLA.getValueAt(fila,1).toString());
            TXTEXISTENCIAS.setText(TABLA.getValueAt(fila,2).toString());
            TXTCOSTO.setText(TABLA.getValueAt(fila,3).toString());
            TXTPROVEEDOR.setText(TABLA.getValueAt(fila,4).toString());
        }
        else{
            JOptionPane.showMessageDialog(null, "NINGUNA FILA SELECIONADA");
        }
 



BOTON BUSCAR
try{
            String sql="SELECT NOMBREs, APELLIDO_P, APELLIDO_M, DIRECION, RFC, TELEFONO FROM cliente WHERE ID= "+TXTNUM.getText();
            PreparedStatement pst=con. cn.prepareStatement(sql);
            ResultSet resultado=pst.executeQuery();
            while(resultado.next()){
                TXTNOM.setText(resultado.getString("NOMBREs"));
                TXTAP_P.setText(resultado.getString("APELLIDO_P"));
                TXTAP_M.setText(resultado.getString("APELLIDO_M"));
                TXTDIC.setText(resultado.getString("DIRECION"));
                TXTRFC.setText(resultado.getString("RFC"));
                TXTTEL.setText(resultado.getString("TELEFONO"));
            }
        }catch (Exception ex ){
            JOptionPane.showMessageDialog(null, " FAVOR DE INTORDUCIR UN DATO VALIDO ");
            TXTNUM.setText(" ");
        }
BOTON REGISTRAR
CLIENTE abrir=new CLIENTE();
        abrir.setVisible(true);
BOTON LIMPIAR
TXTNUM.setText(" ");
        TXTNOM.setText(" ");
        TXTAP_P.setText(" ");
        TXTAP_M.setText(" ");
        TXTDIC.setText(" ");
        TXTRFC.setText(" ");
        TXTTEL.setText(" ");
BOTON GENERAR NOTA
if(CANTIDAD1.equals("")){
            CANTIDAD1.setText("0");
        }
        if(CANTIDAD2.equals("")){
            CANTIDAD2.setText("0");
        }
        if(CANTIDAD3.equals("")){
            CANTIDAD3.setText("0");
        }
        if(CANTIDAD4.equals("")){
            CANTIDAD4.setText("0");
        }
        if(CANTIDAD5.equals("")){
            CANTIDAD5.setText("0");
        }
        String canActual="";
        int res=0;
        try{
            Class.forName("com.mysql.jdbc.Driver");
            cn = DriverManager.getConnection("jdbc:mysql://localhost/proyecto", "root", "KAKASHY");
            Statement st= cn.createStatement();
            ResultSet rt=st.executeQuery("SELECT * FROM producto WHERE CODIGO="+ID1.getText());
            while(rt.next()){
                canActual=rt.getString("EXISTENCIAS");
            }
                int cantidadActual=Integer.parseInt(canActual), resta=Integer.parseInt(CANTIDAD1.getText());
                res=cantidadActual-resta;
        } catch (Exception e) {
        }
        try{
            Class.forName("com.mysql.jdbc.Driver");
            cn = DriverManager.getConnection("jdbc:mysql://localhost/proyecto", "root", "KAKASHY");
            Statement stm= cn.createStatement();
            PreparedStatement st=cn.prepareStatement("UPDATE producto SET EXISTENCIAS='"+res+"'"
                +"WHERE CODIGO='"+ID1.getText()+"'");
            st.executeUpdate();
        }catch (Exception e) {
        }
        //------------------------------------------------------------------------------------------
        String canActual2="";
        int res2=0;
        try{
            Class.forName("com.mysql.jdbc.Driver");
            cn = DriverManager.getConnection("jdbc:mysql://localhost/proyecto", "root", "KAKASHY");
            Statement st= cn.createStatement();
            ResultSet rt=st.executeQuery("SELECT * FROM producto WHERE CODIGO="+ID2.getText());
            while(rt.next()){
                canActual=rt.getString("EXISTENCIAS");                
            }
            int cantidadActual=Integer.parseInt(canActual2), resta=Integer.parseInt(CANTIDAD2.getText());
                res2=cantidadActual-resta;
        } catch (Exception e) {
        }
        try{
            Class.forName("com.mysql.jdbc.Driver");
            cn = DriverManager.getConnection("jdbc:mysql://localhost/proyecto", "root", "KAKASHY");
            Statement stm= cn.createStatement();
            PreparedStatement st=cn.prepareStatement("UPDATE producto SET EXISTENCIAS='"+res2+"'"
                +"WHERE CODIGO='"+ID2.getText()+"'");
            st.executeUpdate();
        }catch (Exception e) {
        }
        //------------------------------------------------------------------------------------------
       String canActual3="";
        int res3=0;
        try{
            Class.forName("com.mysql.jdbc.Driver");
            cn = DriverManager.getConnection("jdbc:mysql://localhost/proyecto", "root", "KAKASHY");
            Statement st= cn.createStatement();
            ResultSet rt=st.executeQuery("SELECT * FROM producto WHERE CODIGO="+ID3.getText());
            while(rt.next()){
                canActual=rt.getString("EXISTENCIAS");
                int cantidadActual=Integer.parseInt(canActual3), resta=Integer.parseInt(CANTIDAD3.getText());
                res3=cantidadActual-resta;
            }
        } catch (Exception ex) {
        }
        try{
            Class.forName("com.mysql.jdbc.Driver");
            cn = DriverManager.getConnection("jdbc:mysql://localhost/proyecto", "root", "KAKASHY");
            Statement stm= cn.createStatement();
            PreparedStatement st=cn.prepareStatement("UPDATE producto SET EXISTENCIAS='"+res3+"'"
                +"WHERE CODIGO='"+ID3.getText()+"'");
            st.executeUpdate();
        }catch (Exception ex) {
        }
        //------------------------------------------------------------------------------------------
        String canActual4="";
        int res4=0;
        try{
            Class.forName("com.mysql.jdbc.Driver");
            cn = DriverManager.getConnection("jdbc:mysql://localhost/proyecto", "root", "KAKASHY");
            Statement st= cn.createStatement();
            ResultSet rt=st.executeQuery("SELECT * FROM producto WHERE CODIGO="+ID4.getText());
            while(rt.next()){
                canActual=rt.getString("EXISTENCIAS");
                int cantidadActual=Integer.parseInt(canActual), resta=Integer.parseInt(CANTIDAD4.getText());
                res=cantidadActual-resta;
            }
        } catch (Exception ex) {
        }
        try{
            Class.forName("com.mysql.jdbc.Driver");
            cn = DriverManager.getConnection("jdbc:mysql://localhost/proyecto", "root", "KAKASHY");
            Statement stm= cn.createStatement();
            PreparedStatement st=cn.prepareStatement("UPDATE producto SET EXISTENCIAS='"+res+"'"
                +"WHERE CODIGO='"+ID4.getText()+"'");
            st.executeUpdate();
        }catch (Exception ex) {
        }
        //------------------------------------------------------------------------------------------
        String canActual5="";
        int res5=0; 
        try{
            Class.forName("com.mysql.jdbc.Driver");
            cn = DriverManager.getConnection("jdbc:mysql://localhost/proyecto", "root", "KAKASHY");
            Statement st= cn.createStatement();
            ResultSet rt=st.executeQuery("SELECT * FROM producto WHERE CODIGO="+ID5.getText());
            while(rt.next()){
                canActual=rt.getString("EXISTENCIAS");
                int cantidadActual=Integer.parseInt(canActual), resta=Integer.parseInt(CANTIDAD5.getText());
                res=cantidadActual-resta;
            }
        } catch (Exception ex) {
        }
        try{
            Class.forName("com.mysql.jdbc.Driver");
            cn = DriverManager.getConnection("jdbc:mysql://localhost/proyecto", "root", "KAKASHY");
            Statement stm= cn.createStatement();
            PreparedStatement st=cn.prepareStatement("UPDATE producto SET EXISTENCIAS='"+res+"'"
                +"WHERE CODIGO='"+ID5.getText()+"'");
            st.executeUpdate();
        }catch (Exception ex) {
        }
BOTON BUSCAR
try{
            String sql="SELECT NOMBRE, COSTO FROM producto WHERE CODIGO= "+ID1.getText();
            PreparedStatement pst=con. cn.prepareStatement(sql);
            ResultSet resultado=pst.executeQuery();
            while(resultado.next()){
                DESCRIPCION1.setText(resultado.getString("NOMBRE"));
                PRECIO1.setText(resultado.getString("COSTO"));
            }
        }catch (Exception ex ){
            JOptionPane.showMessageDialog(null, " FAVOR DE INTORDUCIR UN DATO VALIDO ");
            ID1.setText(" ");
        }
BOTON CALCULAR
String inventario=""; 
        double inventarioNumero=0;
        try{
            Class.forName("com.mysql.jdbc.Driver");
            cn = DriverManager.getConnection("jdbc:mysql://localhost/proyecto", "root", "KAKASHY");
            Statement st= cn.createStatement();
            ResultSet rt=st.executeQuery("SELECT * FROM producto WHERE CODIGO="+ID1.getText());
            while(rt.next()){
            inventarioNumero=Double.parseDouble(inventario=rt.getString("existenciaActual"));
        }
    }catch(Exception e){
    }
        //////////////////////////////////////////////////////////////////////////////////
         try{
             String corregir=PRECIO1.getText();
              String almacenar="";
        for(int i=1;i<corregir.length();i++){
            almacenar+=corregir.charAt(i);
        }
            double digito1=Double.parseDouble(this.PRECIO1.getText());
            double digito2=Double.parseDouble(this.CANTIDAD1.getText());
             double resultado=0;        
            resultado=digito1*digito2;
        IMPORTE1.setText(String.valueOf(resultado));        
        }catch(Exception e){
          JOptionPane.showMessageDialog(null,"Error el campo tiene un valor invalido o esta vacio \n"+
                  "El campo de 'Cantidad solo admite numeros'");
            CANTIDAD1.setText(" ");            
        }
BOTON TOTAL
String num1=IMPORTE1.getText();
        String num2=IMPORTE2.getText();
        String num3=IMPORTE3.getText();
        String num4=IMPORTE4.getText();
        String num5=IMPORTE5.getText();
        if(num1.equals("")){
            num1="0";
        }
        if(num2.equals("")){
            num2="0";
        }
        if(num3.equals("")){
            num3="0";
        }
        if(num4.equals("")){
            num4="0";
        }
        if(num5.equals("")){
            num5="0";       }
        double n1;
        double n2;
        double n3;
        double n4;
        double n5;
        n1=Double.parseDouble(num1);
        n2=Double.parseDouble(num2);
        n3=Double.parseDouble(num3);
        n4=Double.parseDouble(num4);
        n5=Double.parseDouble(num5);
        double res=n1+n2+n3+n4+n5;
        TXTSUB.setText(String.valueOf(res));
        double res1=res*0.16;
        TXTIVA.setText(String.valueOf(res1));
        double res2=res+res1;
        TXTTOTAL.setText(String.valueOf(res2));
BOTON LIMPIAR
ID1.setText(" ");
        ID2.setText(" ");
        ID3.setText(" ");
        ID4.setText(" ");
        ID5.setText(" ");
        CANTIDAD1.setText(" ");
        CANTIDAD2.setText(" ");
        CANTIDAD3.setText(" ");
        CANTIDAD4.setText(" ");
        CANTIDAD5.setText(" ");
        DESCRIPCION1.setText(" ");
        DESCRIPCION2.setText(" ");
        DESCRIPCION3.setText(" ");
        DESCRIPCION4.setText(" ");
        DESCRIPCION5.setText(" ");
        PRECIO1.setText(" ");
        PRECIO2.setText(" ");
        PRECIO3.setText(" ");
        PRECIO4.setText(" ");
        PRECIO5.setText(" ");
        IMPORTE1.setText(" ");
        IMPORTE2.setText(" ");
        IMPORTE3.setText(" ");
        IMPORTE4.setText(" ");
        IMPORTE5.setText(" ");
        TXTSUB.setText(" ");
        TXTIVA.setText(" ");
        TXTTOTAL.setText(" ");
 



BOTON GUARDAR
CONEXION cc=new CONEXION();
        try{
            cc.Connection();
        }catch (Exception ex){
        }
        String nombre, a_p, a_m , dic, rfc, tel,email;
        String sql="";
        nombre=TXTNOM.getText();
        a_p=TXTAP_P.getText();
        a_m=TXTAP_M.getText();
        dic=TXTDIC.getText();
        rfc=TXTRFC.getText();
        tel=TXTTEL.getText();
        email=TXTEMAIL.getText();
        sql="INSERT INTO cliente (NOMBREs, APELLIDO_P, APELLIDO_M, DIRECION, RFC, TELEFONO, EMAIL) VALUES "
        + "(?,?,?,?,?,?,?)";
        try{
            PreparedStatement pst=cc. cnx.prepareStatement(sql);
            pst.setString(1,nombre);
            pst.setString(2,a_p);
            pst.setString(3,a_m);
            pst.setString(4,dic);
            pst.setString(5,rfc);
            pst.setString(6,tel);
            pst.setString(7,email);
            pst.executeUpdate();
            JOptionPane.showMessageDialog(null, "NUEVO PRODUCTO REGISTRADO");
            mostrartabla();
            TXTNOM.setText("");
            TXTAP_P.setText("");
            TXTAP_M.setText("");
            TXTDIC.setText("");
            TXTRFC.setText("");
            TXTTEL.setText("");
            TXTEMAIL.setText("");
        }catch (Exception e){
            JOptionPane.showMessageDialog(null, "CLIENTE NO REGISTRADO");
        }
BOTON ELIMINAR
int fila=TABLA.getSelectedRow();
        String valor=TABLA.getValueAt(fila,0).toString();
        if(fila>=0){
            try{
                PreparedStatement pps=cn.prepareStatement("DELETE FROM cliente WHERE ID='"+valor+"'");
                pps.executeUpdate();
                JOptionPane.showMessageDialog(null, "REGISTRO ELIMINADO");
                mostrartabla();
            }catch (Exception ex){
                JOptionPane.showMessageDialog(null, "SELECIONE UNA FILA");
            }
BOTON MODIFICAR
int fila= TABLA.getSelectedRow();
        if(fila>=0){
            BUSCAR.setText(TABLA.getValueAt(fila,0).toString());
            TXTNOM.setText(TABLA.getValueAt(fila,1).toString());
            TXTAP_P.setText(TABLA.getValueAt(fila,2).toString());
            TXTAP_M.setText(TABLA.getValueAt(fila,3).toString());
            TXTDIC.setText(TABLA.getValueAt(fila,4).toString());
            TXTRFC.setText(TABLA.getValueAt(fila,5).toString());
            TXTTEL.setText(TABLA.getValueAt(fila,6).toString());
            TXTEMAIL.setText(TABLA.getValueAt(fila,7).toString());
        }
        else{
            JOptionPane.showMessageDialog(null, "NINGUNA FILA SELECIONADA");
        }
BOTON ACTUALIZAR
try{
            Class.forName("com.mysql.jdbc.Driver");
            cn = DriverManager.getConnection("jdbc:mysql://localhost/proyecto", "root", "KAKASHY");
            PreparedStatement stm=cn.prepareStatement("UPDATE cliente SET NOMBREs='"+TXTNOM.getText()+
                "', APELLIDO_P='"+TXTAP_P.getText()+ "', APELLIDO_M='"+TXTAP_M.getText()
                +"', DIRECION='"+TXTDIC.getText()+"', RFC= '"+TXTRFC.getText()+"', TELEFONO='"+TXTTEL.getText()
                +"',EMAIL='"+TXTEMAIL.getText()+"' WHERE ID='"+BUSCAR.getText()+"'");
            stm.executeUpdate();
            JOptionPane.showMessageDialog(null, "DATOS ACTUALIZADOS");
            mostrartabla();
        }catch (Exception ex){
            JOptionPane.showMessageDialog(null, "DATOS NO ACTUALIZADOS");
        }

