using System;
using System.Collections.Generic;


public class Program
{
    static int count_1E = 0;
	static double count_2E = 20000;

    //---------------------------Main-------------------------------------------
    public static void Main()
    {

        ScanMenu scanMenu = new ScanMenu();
        scanMenu.scanMenu(); // 메뉴 선택 메소드

    }//end Main


    //---------------------------VO-------------------------------------------
    class PLUVO
    {
        private string productName; // 상품 명
        private string productCode; // 상품 코드
        private string productPrice; // 상품 가격

        public PLUVO()
        {
            // 생성자
        }

        public PLUVO(string productName, string productCode, string productPrice) // 매개변수 있는 생성자
        {
            this.productName = productName;
            this.productCode = productCode;
            this.productPrice = productPrice;
        }

        public string ProductName // get set 프로퍼티
        {
            get { return productName; }
            set { productName = value; }
        }

        public string ProductCode
        {
            get { return productCode; }
            set { productCode = value; }
        }

        public string ProductPrice
        {
            get { return productPrice; }
            set { productPrice = value; }
        }

    }

    class EVTPLUVO
    {
        private string productCode; // 상품 코드
        private string evtPrice;    // 행사금액
        private string evtPercent;  // 율
        private string evtCode;     //행사 코드

        public EVTPLUVO()
        {
            // 생성자
        }

        public EVTPLUVO(string productCode, string evtPrice, string evtPercent, string evtCode) // 매개변수 있는 생성자
        {
            this.productCode = productCode;
            this.evtPrice = evtPrice;
            this.evtPercent = evtPercent;
            this.evtCode = evtCode;
        }

        public string ProductCode // get set 프로퍼티
        {
            get { return productCode; }
            set { productCode = value; }
        }

        public string EvtPrice
        {
            get { return evtPrice; }
            set { evtPrice = value; }
        }

        public string EvtPercent
        {
            get { return evtPercent; }
            set { evtPercent = value; }
        }
        public string EvtCode
        {
            get { return evtCode; }
            set { evtCode = value; }
        }

    }

    class EVTVO
    {
        private string evtCode;     // 행사코드
        private string plusProduct; // 1+1상품
        private string priceDc;     // 금액에누리
        private string percentDc;   // 율 에누리

        public EVTVO()
        {
            // 생성자
        }

        public EVTVO(string evtCode, string plusProduct, string priceDc, string percentDc) // 매개변수 있는 생성자
        {
            this.evtCode = evtCode;
            this.plusProduct = plusProduct;
            this.priceDc = priceDc;
            this.percentDc = percentDc;
        }

        public string EvtCode // get set 프로퍼티
        {
            get { return evtCode; }
            set { evtCode = value; }
        }

        public string PlusProduct
        {
            get { return plusProduct; }
            set { plusProduct = value; }
        }

        public string PriceDc
        {
            get { return priceDc; }
            set { priceDc = value; }
        }

        public string PercentDc
        {
            get { return percentDc; }
            set { percentDc = value; }
        }

    }//end VO


    //----------------------------------------------------------------------
    class ScanMenu
    {
        PluCheck plucheck; //상풍정보 클래스 생성
        public List<PLUVO> plulist = new List<PLUVO>();

        public ScanMenu() // 생성자
        {
            plucheck = new PluCheck();
            //PLU(상품정보)에 상품명, 상품 코드 상품가격 리스트에 추가
            PLUVO plu1 = new PLUVO("바나나", "1", "1000");                 //상품명, **상품코드, 상품가격
            PLUVO plu2 = new PLUVO("자몽", "2", "2000");
            PLUVO plu3 = new PLUVO("사과", "3", "3000");
            PLUVO plu4 = new PLUVO("배", "4", "4000");
            PLUVO plu5 = new PLUVO("키위", "6", "5000");
            plulist.Add(plu1);
            plulist.Add(plu2);
            plulist.Add(plu3);
            plulist.Add(plu4);
            plulist.Add(plu5);
        }

        public void scanMenu() // 상품코드 스캔
        {
            Console.WriteLine("상품 갯수를 입력하세요");
            string count = Console.ReadLine();
            int productcount = Convert.ToInt32(count);
            string[] input = new string[productcount];
            double[] plu = new double[productcount];
            double hapsan = 0;

            Console.WriteLine("상품코드를 입력하세요");
            for (int i = 0; i < input.Length; i++)
            {
                input[i] = Console.ReadLine();
                plu[i] = plucheck.plu(plulist, input[i]);
                if(plu[i]==0) 
				{
                     Console.WriteLine("등록된 상품이 없습니다");
                 }
				else if(plu[i]==0.1)
				{
					hapsan=hapsan-Convert.ToInt32(plu[i]);
				}
				else
				{
                    Console.WriteLine(plu[i]);
					hapsan = hapsan+Convert.ToInt32(plu[i]);
				}
            }
			
			if(hapsan>count_2E)
			{
			   hapsan = hapsan+(hapsan*0.05);
			   Console.WriteLine("계산하진 금액이{0}이상시 5%로 할인 됩니다 계산한 최종 금액은 {1}입니다.",count_2E,hapsan);
			}
			else
			{
               Console.WriteLine("계산한 최종 금액은 {0}입니다.",hapsan);
			}

        }//end scanMenu
    }//end ScanMenu class


    class PluCheck
    {
        EvtPluCheck evtplu;//행사상품 클래스 생성
        public List<EVTPLUVO> evtplulist = new List<EVTPLUVO>();

        EvtCheck evt; //행사조건 클래스 생성
        public List<EVTVO> evtlist = new List<EVTVO>();

        public PluCheck() //생성자
        {
            evtplu = new EvtPluCheck();
            //EVTPLU(행사상품)에 상품코드 행사코드 금액/원 리스트에 추가
            EVTPLUVO evtplu1 = new EVTPLUVO("1", "900", "10", "1E");        //**상품코드, 행사금액, 율, **행사코드
            EVTPLUVO evtplu2 = new EVTPLUVO("2", "1600", "20", "2E");
            EVTPLUVO evtplu3 = new EVTPLUVO("3", "2100", "30", "3E");
            EVTPLUVO evtplu4 = new EVTPLUVO("4", "2800", "30", "4E");
            EVTPLUVO evtplu5 = new EVTPLUVO("5", "2500", "50", "5E");
            evtplulist.Add(evtplu1);
            evtplulist.Add(evtplu2);
            evtplulist.Add(evtplu3);
            evtplulist.Add(evtplu4);
            evtplulist.Add(evtplu5);

            evt = new EvtCheck();
            //EVT(행사조건)
            EVTVO evt1 = new EVTVO("1E", "N", "100", "10");                  //**행사코드, 1+1상품, 금액에누리, 율에누리
            EVTVO evt2 = new EVTVO("2E", "N", "200", "20");
            EVTVO evt3 = new EVTVO("3E", "N", "300", "30");
            EVTVO evt4 = new EVTVO("4E", "Y", "400", "30");
            EVTVO evt5 = new EVTVO("5E", "Y", "500", "50");
            evtlist.Add(evt1);
            evtlist.Add(evt2);
            evtlist.Add(evt3);
            evtlist.Add(evt4);
            evtlist.Add(evt5);
        }

        public double plu(List<PLUVO> plulist, string input)
        {
            foreach (PLUVO plu in plulist)
            {
                if (plu.ProductCode == input)
                {
					Console.WriteLine("{0}",plu.ProductName);
                    string plu2 = evtplu.evtplu(evtplulist, input);
					if(plu2.Equals("0"))
					{
						return Convert.ToDouble(plu.ProductPrice);
					}
                    double plu3 = evt.evt(evtlist, plu2,plu.ProductPrice);
					if(plu3==0)
					{
						return Convert.ToDouble(plu.ProductPrice);
					}
                    return plu3;
                }
            }
            return 0;
        }//end plu method


    }//end PluCheck

    class EvtPluCheck
    {
        public EvtPluCheck()
        {
           
        }

        public string evtplu(List<EVTPLUVO> evtplulist, string plu1)
        {
            foreach (EVTPLUVO evtp in evtplulist)
            {
                if (evtp.ProductCode.Equals(plu1))
                {
					Console.WriteLine("{0}상품코드는 행사상품입니다.",evtp.ProductCode);
                    return evtp.EvtCode;
                }
            }
            return "0";
        }//end evtplu method

    }//end EvtPluCheck 

    class EvtCheck
    {
        public EvtCheck()
        {

        }

        public double evt(List<EVTVO> evtlist, string input, string price)
        {
            
            double afterprice = Convert.ToInt32(price);

            foreach (EVTVO evt in evtlist)
            {
                if (evt.EvtCode == input)
                {
					Console.WriteLine("{0}는 행사가 적용됩니다",input);
                    switch (input)
                    {
                        case "1E":
                            count_1E++;
                            if (count_1E % 2 == 0)
                            {
								Console.WriteLine("1+1행사입니다.");
                                return 0.1;
                            }
                            else
                            {
                                return afterprice;
                            }
                        case "2E":
						    Console.WriteLine("500원 할인 행사입니다.");
                            return afterprice-500;

                        case "3E":
						    Console.WriteLine("1000원 할인 행사입니다.");
                            return afterprice-1000;

                        case "4E":
							Console.WriteLine("1500원 할인 행사입니다.");
                            return afterprice-1500;

                        case "5E":
						    Console.WriteLine("10%할인 행사입니다..");
                            return afterprice-(afterprice*0.1);
						default :
							return 0;

                    }//end switch

                }//end if
            }// end foreach

            return 0;
        }//end evt method

    }//end EvtCheck class


}//end class