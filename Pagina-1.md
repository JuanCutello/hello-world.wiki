### ### ### Here's a part of the service, we're sending the country as usual:

		<PAY_GetInstallment xmlns="http://xml.amadeus.com/TINSAQ_10_1_1A">
			<creditCardDetails>
				<ccInfo>
					<vendorCode>#transform(${cc0.cardType},CAB:CA,EC:EL)</vendorCode>
					<cardNumber>${cc0.number}</cardNumber>
					<expiryDate>#numberLength(${cc0.expirationMonth},2)#last(${cc0.expirationYear},2)</expiryDate>
					<ccHolderName>DIEGO OLIVEIRA</ccHolderName>
					<cardCountryOfIssuance>BR</cardCountryOfIssuance>
				</ccInfo>
			</creditCardDetails>