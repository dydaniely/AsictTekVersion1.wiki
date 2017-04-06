Welcome to the AsictTekVersion1 wiki!

package advanceClaims.io;

import java.util.ArrayList;
import java.util.List;
import javax.xml.bind.JAXBElement;
import javax.xml.bind.annotation.XmlAccessType;
import javax.xml.bind.annotation.XmlAccessorType;
import javax.xml.bind.annotation.XmlElement;
import javax.xml.bind.annotation.XmlElementRef;
import javax.xml.bind.annotation.XmlElementRefs;
import javax.xml.bind.annotation.XmlRootElement;
import javax.xml.bind.annotation.XmlType;


/**
 * <p>Java class for anonymous complex type.
 * 
 * <p>The following schema fragment specifies the expected content contained within this class.
 * 
 * <pre>
 * &lt;complexType>
 *   &lt;complexContent>
 *     &lt;restriction base="{http://www.w3.org/2001/XMLSchema}anyType">
 *       &lt;choice>
 *         &lt;group ref="{}ACORDREQ"/>
 *         &lt;group ref="{}ACORDRSP"/>
 *       &lt;/choice>
 *     &lt;/restriction>
 *   &lt;/complexContent>
 * &lt;/complexType>
 * </pre>
 * 
 * 
 */
@XmlRootElement(name = "ACORD")
@XmlAccessorType(XmlAccessType.FIELD)
@XmlType(name = "", propOrder = {
    "content"
})

public class ACORD {

    @XmlElementRefs({
        @XmlElementRef(name = "SignonRq", type = SignonRq.class, required = false),
        @XmlElementRef(name = "BaseSvcRs", type = JAXBElement.class, required = false),
        @XmlElementRef(name = "Status", type = Status.class, required = false),
        @XmlElementRef(name = "SignonRs", type = SignonRs.class, required = false),
        @XmlElementRef(name = "BaseSvcRq", type = JAXBElement.class, required = false),
        @XmlElementRef(name = "SignoffRs", type = SignoffRs.class, required = false),
        @XmlElementRef(name = "SuppressNotificationInd", type = JAXBElement.class, required = false),
        @XmlElementRef(name = "ClaimsSvcRq", type = ClaimsSvcRq.class, required = false),
        @XmlElementRef(name = "ClaimsSvcRs", type = ClaimsSvcRs.class, required = false),
        @XmlElementRef(name = "PendingResponseInfo", type = PendingResponseInfo.class, required = false),
        @XmlElementRef(name = "SignoffRq", type = JAXBElement.class, required = false)
    })
    protected List<Object> content;

    /**
     * Gets the rest of the content model. 
     * 
     * <p>
     * You are getting this "catch-all" property because of the following reason: 
     * The field name "SuppressNotificationInd" is used by two different parts of a schema. See: 
     * line 2722 of file:/Z:/Idea%20Project/ClaimsIntegration/src/main/resources/MasterFiles/ACORD%20Claims%20Investigation.xsd
     * line 2698 of file:/Z:/Idea%20Project/ClaimsIntegration/src/main/resources/MasterFiles/ACORD%20Claims%20Investigation.xsd
     * <p>
     * To get rid of this property, apply a property customization to one 
     * of both of the following declarations to change their names: 
     * Gets the value of the content property.
     * 
     * <p>
     * This accessor method returns a reference to the live list,
     * not a snapshot. Therefore any modification you make to the
     * returned list will be present inside the JAXB object.
     * This is why there is not a <CODE>set</CODE> method for the content property.
     * 
     * <p>
     * For example, to add a new item, do as follows:
     * <pre>
     *    getContent().add(newItem);
     * </pre>
     * 
     * 
     * <p>
     * Objects of the following type(s) are allowed in the list
     * {@link SignonRq }
     * {@link JAXBElement }{@code <}{@link ACORD.BaseSvcRs }{@code >}
     * {@link Status }
     * {@link SignonRs }
     * {@link JAXBElement }{@code <}{@link ACORD.BaseSvcRq }{@code >}
     * {@link SignoffRs }
     * {@link JAXBElement }{@code <}{@link java.lang.String }{@code >}
     * {@link ClaimsSvcRq }
     * {@link ClaimsSvcRs }
     * {@link PendingResponseInfo }
     * {@link JAXBElement }{@code <}{@link ACORD.SignoffRq }{@code >}
     * 
     * 
     */
    public List<Object> getContent() {
        if (content == null) {
            content = new ArrayList<Object>();
        }
        return this.content;
    }


    /**
     * <p>Java class for anonymous complex type.
     * 
     * <p>The following schema fragment specifies the expected content contained within this class.
     * 
     * <pre>
     * &lt;complexType>
     *   &lt;complexContent>
     *     &lt;restriction base="{http://www.w3.org/2001/XMLSchema}anyType">
     *       &lt;sequence>
     *         &lt;element ref="{}RqUID"/>
     *         &lt;element ref="{}SPName" minOccurs="0"/>
     *         &lt;group ref="{}BASESVCRQMSGS"/>
     *       &lt;/sequence>
     *     &lt;/restriction>
     *   &lt;/complexContent>
     * &lt;/complexType>
     * </pre>
     * 
     * 
     */
    @XmlAccessorType(XmlAccessType.FIELD)
    @XmlType(name = "", propOrder = {
        "rqUID",
        "spName",
        "pendingResponseInqRq"
    })
    public static class BaseSvcRq {

        @XmlElement(name = "RqUID", required = true)
        protected RqUID rqUID;
        @XmlElement(name = "SPName")
        protected java.lang.String spName;
        @XmlElement(name = "PendingResponseInqRq", required = true)
        protected PendingResponseInqRq pendingResponseInqRq;

        /**
         * Gets the value of the rqUID property.
         * 
         * @return
         *     possible object is
         *     {@link RqUID }
         *     
         */
        public RqUID getRqUID() {
            return rqUID;
        }

        /**
         * Sets the value of the rqUID property.
         * 
         * @param value
         *     allowed object is
         *     {@link RqUID }
         *     
         */
        public void setRqUID(RqUID value) {
            this.rqUID = value;
        }

        /**
         * Gets the value of the spName property.
         * 
         * @return
         *     possible object is
         *     {@link java.lang.String }
         *     
         */
        public java.lang.String getSPName() {
            return spName;
        }

        /**
         * Sets the value of the spName property.
         * 
         * @param value
         *     allowed object is
         *     {@link java.lang.String }
         *     
         */
        public void setSPName(java.lang.String value) {
            this.spName = value;
        }

        /**
         * Gets the value of the pendingResponseInqRq property.
         * 
         * @return
         *     possible object is
         *     {@link PendingResponseInqRq }
         *     
         */
        public PendingResponseInqRq getPendingResponseInqRq() {
            return pendingResponseInqRq;
        }

        /**
         * Sets the value of the pendingResponseInqRq property.
         * 
         * @param value
         *     allowed object is
         *     {@link PendingResponseInqRq }
         *     
         */
        public void setPendingResponseInqRq(PendingResponseInqRq value) {
            this.pendingResponseInqRq = value;
        }

    }


    /**
     * <p>Java class for anonymous complex type.
     * 
     * <p>The following schema fragment specifies the expected content contained within this class.
     * 
     * <pre>
     * &lt;complexType>
     *   &lt;complexContent>
     *     &lt;restriction base="{http://www.w3.org/2001/XMLSchema}anyType">
     *       &lt;sequence>
     *         &lt;group ref="{}BASESVCRSMSGS"/>
     *       &lt;/sequence>
     *     &lt;/restriction>
     *   &lt;/complexContent>
     * &lt;/complexType>
     * </pre>
     * 
     * 
     */
    @XmlAccessorType(XmlAccessType.FIELD)
    @XmlType(name = "", propOrder = {
        "pendingResponseInqRs"
    })
    public static class BaseSvcRs {

        @XmlElement(name = "PendingResponseInqRs", required = true)
        protected PendingResponseInqRs pendingResponseInqRs;

        /**
         * Gets the value of the pendingResponseInqRs property.
         * 
         * @return
         *     possible object is
         *     {@link PendingResponseInqRs }
         *     
         */
        public PendingResponseInqRs getPendingResponseInqRs() {
            return pendingResponseInqRs;
        }

        /**
         * Sets the value of the pendingResponseInqRs property.
         * 
         * @param value
         *     allowed object is
         *     {@link PendingResponseInqRs }
         *     
         */
        public void setPendingResponseInqRs(PendingResponseInqRs value) {
            this.pendingResponseInqRs = value;
        }

    }


    /**
     * <p>Java class for anonymous complex type.
     * 
     * <p>The following schema fragment specifies the expected content contained within this class.
     * 
     * <pre>
     * &lt;complexType>
     *   &lt;complexContent>
     *     &lt;restriction base="{http://www.w3.org/2001/XMLSchema}anyType">
     *       &lt;sequence>
     *         &lt;element ref="{}CustId" minOccurs="0"/>
     *       &lt;/sequence>
     *     &lt;/restriction>
     *   &lt;/complexContent>
     * &lt;/complexType>
     * </pre>
     * 
     * 
     */
    @XmlAccessorType(XmlAccessType.FIELD)
    @XmlType(name = "", propOrder = {
        "custId"
    })
    public static class SignoffRq {

        @XmlElement(name = "CustId")
        protected CustId custId;

        /**
         * Gets the value of the custId property.
         * 
         * @return
         *     possible object is
         *     {@link CustId }
         *     
         */
        public CustId getCustId() {
            return custId;
        }

        /**
         * Sets the value of the custId property.
         * 
         * @param value
         *     allowed object is
         *     {@link CustId }
         *     
         */
        public void setCustId(CustId value) {
            this.custId = value;
        }

    }

}
