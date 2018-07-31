using System;
using System.Collections.Generic;


public class Program
{
	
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

        public EVTPLUVO(string evtPrice, string productCode, string evtPercent, string evtCode) // 매개변수 있는 생성자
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

        public EVTVO(string evtCode, string plusProduct, string priceDc ,string percentDc) // 매개변수 있는 생성자
        {
            this.evtCode = evtCode;
            this.plusProduct = plusProduct;
            this.priceDc = priceDc;
			this.percentDc=percentDc;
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
		EvtPluCheck evtplu;//행사상품 클래스 생성
		EvtCheck evt; //행사조건 클래스 생성
		
        public string input = "";
	    public List<PLUVO> plulist= new List<PLUVO>();
		public List<EVTPLUVO> evtplulist= new List<EVTPLUVO>();
		public List<EVTVO> evtlist= new List<EVTVO>();

        public ScanMenu() // 생성자
        {
            plucheck = new PluCheck(); 
		    //PLU(상품정보)에 상품명, 상품 코드 상품가격 리스트에 추가
			PLUVO plu1 = new PLUVO("바나나","0","1000");                 //상품명, **상품코드, 상품가격
			PLUVO plu2 = new PLUVO("자몽","1","2000");
			PLUVO plu3 = new PLUVO("사과","2","3000");
			PLUVO plu4 = new PLUVO("배","3","4000");
			PLUVO plu5 = new PLUVO("키위","4","5000");
			plulist.Add(plu1);
			plulist.Add(plu2);
			plulist.Add(plu3);
			plulist.Add(plu4);
			plulist.Add(plu5);
			
			//EVTPLU(행사상품)에 상품코드 행사코드 금액/원 리스트에 추가
			EVTPLUVO evtplu1 =new EVTPLUVO("0","900","10","1E");        //**상품코드, 행사금액, 율, **행사코드
			EVTPLUVO evtplu2 =new EVTPLUVO("1","1600","20","2E");
			EVTPLUVO evtplu3 =new EVTPLUVO("2","2100","30","3E");
			EVTPLUVO evtplu4 =new EVTPLUVO("3","2800","30","4E");
			EVTPLUVO evtplu5 =new EVTPLUVO("4","2500","50","5E");
			evtplulist.Add(evtplu1);
			evtplulist.Add(evtplu2);
			evtplulist.Add(evtplu3);
			evtplulist.Add(evtplu4);
			evtplulist.Add(evtplu5);
			
			//EVT(행사조건)
			EVTVO evt1 =new EVTVO("0","N","100","10");                  //**행사코드, 1+1상품, 금액에누리, 율에누리
			EVTVO evt2 =new EVTVO("1","N","200","20");
			EVTVO evt3 =new EVTVO("2","N","300","30");
			EVTVO evt4 =new EVTVO("3","Y","400","30");
			EVTVO evt5 =new EVTVO("4","Y","500","50");
			evtlist.Add(evt1);
			evtlist.Add(evt2);
			evtlist.Add(evt3);
			evtlist.Add(evt4);
			evtlist.Add(evt5);
			
			
        }

        public void scanMenu() // 상품코드 스캔
        {
			Console.WriteLine("상품 갯수르 입력하세요");
			string input = Console.ReadLine();
			
			Console.WriteLine("상품코드를 입력하세요 완료가 되었다면 q를 눌러주세요");
			
			
			int ck= plucheck.plu(plulist);
			int ck2=0;
			
			if(ck==1)
			{
			   ck2=evtplu.evtplu(evtplulist);
			}
            
			if(ck2==1)
			{
				evt.evt(evtlist);
			}
			
			
			
		}//end scanMenu
	}//end ScanMenu class
	
	
	class PluCheck{
		
		
		public PluCheck() //생성자
		{
			
		}
		
		public int plu(List<PLUVO> plulist)
		{
			string input = Console.ReadLine();
			foreach(PLUVO plu in plulist)
			{
				if(plu.ProductCode.Contains(input))
				{
					Console.WriteLine("일치하는게 있구만");
					return 1;
				}
				
			}
			return 0;
                             		
			
		}//end plu method
	
		
	}//end PluCheck
	
	class EvtPluCheck {
		
		
	
		public EvtPluCheck()
		{
			
		}
		
		public int evtplu(List<EVTPLUVO> evtplulist)
		{
			string input = Console.ReadLine();
			foreach(EVTPLUVO plu in evtplulist)
			{
				if(plu.ProductCode.Contains(input))
				{
					Console.WriteLine("일치하는게 있구만");
					return 1;
				}
				
			}
			return 0;
		}//end evtplu method
		
	}//end EvtPluCheck 
	
	class EvtCheck{
		
	
		public EvtCheck()
		{
			
		}
		
		public void evt(List<EVTVO> evtlist)
		{
			string input = Console.ReadLine();
			foreach(EVTVO plu in evtlist)
			{
				if(plu.EvtCode.Contains(input))
				{
					Console.WriteLine("일치하는게 있구만");
				}
				
			}
		}//end evt method
			
	}//end EvtCheck class
	

}//end class