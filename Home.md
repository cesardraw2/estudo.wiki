`JAVA - Exemplo de relatório em A4 para ser utilizado comm wkhtmltopdf

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<%
	response.setHeader("Cache-Control","no-cache"); 
	response.setHeader("Pragma","no-cache"); 
	response.setDateHeader ("Expires", -1);
%>
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="pt-br" lang="pt-br">
<%@ taglib prefix="s" uri="/struts-tags"%>
<%@ taglib prefix="sx" uri="/struts-dojo-tags"%>
<%@page contentType="text/html" pageEncoding="UTF-8"%>
	<head>
		<meta http-equiv="X-UA-Compatible" content="IE=Edge,chrome=1" />
		<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
		<title>CERTIFICADO CADASTUR v1.8</title>
		<link rel="shortcut icon" href="imgs/cadastur.ico">

		<style type="text/css">
			html,body {
				margin: 0px;
				padding: 0px;
				-webkit-box-sizing: border-box;
				-moz-box-sizing: border-box;
				-o-box-sizing: border-box;
				box-sizing: border-box;
			}
			
			html {
				font-size: 62.5%;
			}
			
			body {
				height: 26.2323cm;
				width: 37.1cm;
				font-family: Arial, Helvetica, sans-serif;
				font-size: 1em; /*1em = 10px*/
			}
			
			div#a4paper {
				height: 100%;
				width: 100%;
				margin: 0;
				padding: 0;
				background: url('imgs/certificadoGuiaTurismo.jpg') center center;
				-webkit-background-size: cover;
				-moz-background-size: cover;
				-o-background-size: cover;
				background-size: cover;
			}
			
			.longText {
				white-space: -moz-pre-wrap; /* Mozilla */
				white-space: -o-pre-wrap; /* Opera 7 */
				white-space: pre-wrap;  /* CSS 2.1 */
				white-space: pre-line; /* CSS 3 */
				word-wrap: break-word; /* IE */
			}
			
			.table, .row {
				width: 100%;
				margin: 0;
				padding: 0;
			}
			
			.table {
				display: table;
				height: 100%;
			}
			
			.row {
				display: table-row;
			}
			
			.cell {
				display: table-cell;
			}
			
			.left-content {
				width: 45%;
				padding-left: 6%;
				padding-right: 3%;
			}
			
			.right-content {
				width: 37%;
				padding-left: 3%;
				padding-right: 6%;
			}
			
			.w-100 {
				width: 100%;
			}
			
			.text-center {
				text-align: center;
			}
			
			.text-left {
				text-align: left;
			}
			
			.pt-115 {
				padding-top: 115px;
			}
			
			p {
				padding: 0;
				margin: 10px 0px 10px 0px;
				margin-top: 0px;
			}
			
			.bold {
				font-weight: bold;
			}
    		
    		.blue {
			    color: rgb(4,57,126);
    		}
    		
    		.small-font {
    			font-size: 1.6em;
    		}
    		
    		.medium-font {
    			font-size: 2.2em;
    		}
    		
    		.medium-font-2x {
    			font-size: 2.6em;
    		}
    		
    		.big-font {
    			font-size: 3.4em;
    		}
    		
    		.big-font-2x {
    			font-size: 5em;
    		}
    		
    		.big-font-3x {
    			font-size: 6.9em;
    		}
    		
    		.float-left {
    			float: left;
    		}
    		
    		.float-right {
    			float: right;
    		}
    		
    		.clear-both {
    			clear: both;
    		}
    		
    		img.assinatura {
    			margin-bottom: 10px;
    		}
    		
    		.authenticity {
    			width: 390px;
			    margin-left: 25px;
    		}
    		
    		.uppercase {
    			text-transform: uppercase;
    		}
			
		</style>
	</head>

	<body>
		<div id="a4paper">
			<div class="table">
				<div class="row">
					<div class="cell text-center pt-115 w-100">
						<p class="mtur bold blue small-font">Ministério do Turismo</p>
						<p class="big-font-3x">CERTIFICADO CADASTUR</p>
						
						<p class="big-font-2x uppercase blue bold">{certDto.noTipoAtividade}</p>
						<p class="big-font bold">${certDto.coCertificadoOficial}</p>
						
						<p class="medium-font-2x">Brasília/DF - Válido de  ${certDto.dtPeriodoValidadeIni} a  ${certDto.dtPeriodoValidadeTerm}</p>
					</div>
				</div>
				<div class="row medium-font">
					<div class="cell w-100">
						<div class="left-content float-left">
							<p class="blue bold">Nome Fantasia:</p>
							<p class="longText uppercase">${certDto.noFantasiaAtividade}</p>
							
							<p class="blue bold">Razão Social:</p>
							<p class="longText uppercase">${certDto.noRazaoSocialAtividade}</p>
							
							<p class="blue bold">CNPJ:</p>
							<p class="longText">${certDto.coCnpj}</p>
						</div>
						<div class="right-content float-right">
							<p class="blue bold">Endereço:</p>
							<p class="longText">${certDto.edLogradouro}<br />${certDto.noBairro} - CEP: ${certDto.coCep}</p>
							
							<p class="blue bold">Cidade/UF:</p>
							<p class="longText">${certDto.noLocalidade}/${certDto.sgUf}</p>
							
							<p class="blue bold">Natureza Jurídica:</p>
							<p class="longText">${certDto.noTipoEmpresa}</p>
						</div>
						<div class="clear-both"></div>
					</div>
				</div>
				<div class="row">
					<div class="cell text-center w-100">
						<img class="assinatura" height="80" src="imgs/assinatura_sf.png">
						
						<p class="small-font longText bold">Hercy Ayres Rodrigues Filho</p>
						<p class="small-font longText bold">Secretário Nacional de Qualificação e Promoção do Turismo – Interino</p>
					</div>
				</div>
				<div class="row">
					<div class="cell w-100 text-center">
						<p class="authenticity small-font longText">A autenticidade deste certificado pode ser constatada no endereço eletrônico www.cadastur.turismo.gov.br</p>
					</div>
				</div>
			</div>
		</div>
	</body>
</html>

`