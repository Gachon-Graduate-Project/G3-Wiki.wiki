## 1. Data Crawling Cdoe
### (1) Barcode number to find out the name of the product.
```python
##################### app.py (Flask server) #####################
app = Flask(__name__)
# bp = Blueprint('image', __name__, url_prefix='/image')

@app.route('/barcode/<barcode_number>', methods=['GET'])
def crawl_product_info_barcode(barcode_number):
    # 바코드 번호 받아와서 해당 번호로 크롤링 진행
    return crawl.crawl_with_barcode(barcode_number)

if __name__ == '__main__':
    app.run(host='localhost', port=5000, debug=True)

##################### crawl with barcode #####################
def crawl_with_barcode(barcode):
    try:
        response = requests.get('http://www.koreannet.or.kr/home/hpisSrchGtin.gs1?gtin=' + barcode)
    
        if response.status_code == 200:
            html = response.text
            soup = BeautifulSoup(html, 'html.parser')

            product_name = soup.select_one('body > div > div.subCont > div > div.contRight.f_left > div:nth-child(4) > dl > div > div.productTit').get_text()
            product_name = product_name.strip()
            product_name = ' '.join(product_name.split()).strip(barcode).strip()

            product_image = soup.select_one('body > div > div.subCont > div > div.contRight.f_left > div:nth-child(4) > dl > div > div.detailImg > div > img').get('src')
    except ValueError:
        raise '해당 바코드 번호에 대한 정보가 없습니다.'

    return jsonify({
        'product_name': product_name,
        'product_image': product_image
    })
```
### (2) Product name to find out the lowest price among other shopping malls (Naver Shopping)
```python
##################### app.py (Flask server) #####################
app = Flask(__name__)
# bp = Blueprint('image', __name__, url_prefix='/image')

@app.route('/products/')
def crawl_product_info_name():
    product_name = request.args.get('name')
    page = request.args.get('page')
    return crawl.crawl_with_name(product_name, page)

##################### crawl with product name #####################
def crawl_with_name(name, page):
    result = []
    try:
        url = 'https://openapi.naver.com/v1/search/shop?query={}&display={}'.format(quote(name), page)
        request = urllib.request.Request(url)
        request.add_header('X-Naver-Client-Id', naver_secret['NAVER_API_CLIENT_ID'])
        request.add_header('X-Naver-Client-Secret', naver_secret['NAVER_API_CLIENT_SECRET'])

        response = urllib.request.urlopen(request)
        search_result = json.loads(response.read().decode('utf-8'))['items']
        
        for product in search_result:
            title = cleanhtml(product['title'])   # 상품 이름
            image = product['image']   # 상품 이미지
            lprice = product['lprice']   # 상품 가격 (최저가)
            mallName = product['mallName']   # 상품 판매처
            link = product['link']   # 상품에 대한 링크 (최저가 판매 사이트 링크로 들어갈 수 있음)

            product_json = {
                'title': title,
                'image': image,
                'lprice': lprice,
                'mallName': mallName,
                'link': link
            }
            result.append(product_json)
    except ValueError:
        raise '해당 상품명에 대한 검색 결과가 없습니다.'
    
    return jsonify({
        'search_result': result
    })
```

## 2. Image Classification
If you want to get more code, open the **Gachon-Graduate-Project/Image-Classification** Repository!

- Image Augmentation
- Pre-trained Model (ResNet, VGG, DenseNet etc.)
- Transfer Learning (Change the classifier layer)
- Train (Epoch: 100, Batch-size: 64, lr: 0.01)
- Test

```python
def test_eval(model, data_iter, batch_size):
    with torch.no_grad():
        test_loss = 0
        total = 0
        correct = 0
        model.eval()
        for batch_img, batch_lab in data_iter:
            X = batch_img.to(device)
            Y = batch_lab.to(device)
            y_pred = model(X)
            _, predicted = torch.max(y_pred.data, 1)
            correct += (predicted == Y).sum().item()
            total += batch_img.size(0)
        val_acc = (100 * correct / total)
        model.train()
    return val_acc

if __name__ == '__main__':
    train_transforms = transforms.Compose([transforms.RandomRotation(30),
                                           transforms.CenterCrop(224),
                                           transforms.ToTensor(),
                                           transforms.Normalize([0.485, 0.456, 0.406],
                                                                [0.229, 0.224, 0.225])])

    test_transforms = transforms.Compose([transforms.Resize(255),
                                          transforms.CenterCrop(224),
                                          transforms.ToTensor(),
                                          transforms.Normalize([0.485, 0.456, 0.406],
                                                               [0.229, 0.224, 0.225])])

    train_data = datasets.ImageFolder(DATASET_PATH + '/train', transform=train_transforms)
    test_data = datasets.ImageFolder(DATASET_PATH + '/test', transform=test_transforms)

    train_iter = torch.utils.data.DataLoader(train_data, batch_size=BATCH_SIZE, shuffle=True, num_workers=1)
    test_iter = torch.utils.data.DataLoader(test_data, batch_size=BATCH_SIZE, shuffle=True, num_workers=1)
    pretrained_model = models.resnet50()

    num_ftrs = pretrained_model.fc.in_features
    pretrained_model.fc = nn.Linear(num_ftrs, 4)
    device = torch.device('cuda:0' if torch.cuda.is_available() else 'cpu')
    pretrained_model = pretrained_model.to(device)
    criterion = nn.CrossEntropyLoss()
    optimizer = optim.Adam(pretrained_model.parameters(), lr=LEARNING_RATE)
```