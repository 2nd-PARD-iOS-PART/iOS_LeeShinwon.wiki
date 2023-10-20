# Netflix clone coding

### 개발 일자
2023.10.07 ~ 2023.10.21



<br><br>

### 개발 내용
**Search, Downloads 페이지 구현** 

<img src="https://github.com/2nd-PARD-iOS-PART/iOS_LeeShinwon/assets/82192923/14f66ff2-8240-488d-a1d7-2b29f92b636e" width="250" height="500">

<img src="https://github.com/2nd-PARD-iOS-PART/iOS_LeeShinwon/assets/82192923/1ffa8414-7b44-4cd7-99c6-5b54eaaff4e6" width="250" height="500">


<br><br>
> **1. Search 페이지 구현**
* 코드 상, 구현 파일 위치 <br>
Controller>SearchViewController, Views>SearchTableViewCell, Model>Search

* 핵심 구현 내용
    * **nav 부분** <br>
      navigationController 의 navigationBar를 사용.<br>
      navigationItem의 title에 searchBar 할당.<br>
      navigationItem의 right에 mic UIImage 를 담은 UIBarButtonItem 할당.<br>
      title 과 right을 한 부분처럼 보이게 감싸기 위해, 기존 searchBar의 background를 죽이고, nav의 layer에 background와 cornerRadius를 줌.<br>
      
      ```swift:Controller> SearchViewController.swift
      func makeSearchBar(){
        //class 내부 상단에 searchBar 선언
        
        //searchBar
        searchBar.placeholder = "Search for a show, movie, genre, etc"
        searchBar.searchTextField.backgroundColor = UIColor.clear
        
        //mic icon button
        let imageConfig = UIImage.SymbolConfiguration(pointSize: 13, weight: .regular)
        let mic = UIBarButtonItem(image: UIImage(systemName: "mic.fill", withConfiguration: imageConfig), style: .plain, target: self, action: nil)
        mic.tintColor = .white
        
        //navigationItem으로 searchBar, mic 할당
        navigationItem.rightBarButtonItem = mic
        navigationItem.titleView = searchBar
      
        //navigationItem 감싸서 하나처럼 보이게 하기
        navigationController?.navigationBar.layer.backgroundColor = UIColor(red: 32/255, green: 32/255, blue: 32/255, alpha: 1).cgColor
        navigationController?.navigationBar.layer.cornerRadius = 5
    
        //navigationController?.navigationBar.layer.borderWidth = 10
        //navigationController?.navigationBar.layer.borderColor = UIColor.white.cgColor
      }
      ```


    * tableview 부분




<br>

> **2. Downloads 페이지 구현**<br>


<br><br>

### 회고
개발을 마무리 하지 못하고, 중간고사 기간을 가지는 바람에 개발이 길어졌다. 호흡이 길어지니 의욕이 떨어지는 듯하다. 아직 UIKit 을 거의 모르는 상태여서, 거의 대부분을 공홈 doc 이나 chatGPT, 구글링으로 찾아가면서 구현했다. 이렇게 찾아볼수록 나만의 비법노트가 절실히 필요함을 느꼈다. (정말이지 맨날 똑같은거 몰라서 찾아보는거 짜증난다고...😬) <br>
또한 과제가 업그레이드 되어서 readMe 를 이제 필수로 써야하게 되었지만, 이렇게 구현 내용을 정리하니 뭔가 한게 있는 듯 해서 뿌듯하다. <br>
여전히 개발 시간이 굉장히 많이 걸리고, 구현 하면서도 이해하지 못하는 내용이 많았다. 좀 더 공부가 필요하다. <br>
정신을 바짝 차리고 유능한 UIKit 개발자가 되고싶다... 나도 뭔갈 만들어보고 싶다고... <br>
파트장님이 과제조차 내지 않는 우리에게 하신 말씀이 있었는데... 그 말을 듣고 정신이 확 들었다. <br>
"여러분! 이 상태라면 숏커톤과 롱커톤 때 아무도 우리 iOS 파트를 선택하지 않을거에요!😤 그리고 선택한다고 하더라도 우리는 아무것도 구현할 수 없을거에요!🥹" <br>
진짜 이게 부정할 수 없는 fact여서... 진짜 위급함을 확 느꼈다. 그리고 너무 속상해하는 파트장님과 부파트장님께 죄송하고, 또 죄송한... 🙏🏻
이제라도 열심히 해보겠다... 💪🏻💪🏻💪🏻 <br>
(그리고 이 글을 끝까지 읽은 당신🫵, 고마워...👊🏻)
