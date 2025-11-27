
[Required(ErrorMessage ="vui long nhập mã sản phẩm ")]
        [Display(Name ="Mã sản phẩm ")]
        public int MaSP { get; set; }

//them ảnh
 
             @{
            string imagepath = "~/images/" + item.HinhAnh;

                }
                       <img src="@Url.Content(imagepath)" width="200" />
                        @Html.DisplayFor(modelItem => item.HinhAnh)

// them anh file 
@using (Html.BeginForm("Create", "SanPhams", FormMethod.Post, new { enctype = "multipart/form-data" }))
<img id="output" class="img-rounded" alt="Ảnh" width="180" height="200"
                    />
                <p><label for="ufile" style="cursor: pointer;">Chọn file ảnh</label></p>
                <input name="ImageFile" id="ufile" type="file" style="display: none;"
                       onchange="loadFile(event)" />
<script>
    var loadFile = function (event) {
        var image = document.getElementById('output');
        image.src = URL.createObjectURL(event.target.files[0]);
    }
</script>

// su dung System.IO 
try
            {
                if (ModelState.IsValid)
                {
                    // giống tài liệu: khởi tạo rỗng
                    sanPham.HinhAnh = "";

                    // lấy file từ input name="ImageFile"
                    var f = Request.Files["ImageFile"];

                    if (f != null && f.ContentLength > 0)
                    {
                        // Lấy tên file upload
                        string fileName = Path.GetFileName(f.FileName);

                        // Đường dẫn lưu file trên server (thư mục images)
                        string uploadPath = Server.MapPath("~/images/" + fileName);

                        // Copy & lưu file
                        f.SaveAs(uploadPath);

                        // Lưu tên file vào cột HinhAnh
                        sanPham.HinhAnh = fileName;
                    }

                    db.SanPhams.Add(sanPham);
                    db.SaveChanges();
                    return RedirectToAction("Index");
                }
            }
            catch (Exception ex)
            {
                ViewBag.Error = "Lỗi: " + ex.Message;
            }
//tìm sản phẩm theo giá 
 public ActionResult Index(decimal? searchPrice)
        {
            var sanPhams = db.SanPhams.Include(s => s.HangSanXuat);
            if(searchPrice.HasValue)
            {
                sanPhams = sanPhams.Where(s => s.DonGia >= searchPrice.Value);
            }
            ViewBag.searchPrice = searchPrice;
            return View



@using (Html.BeginForm("Index", "SanPhams", FormMethod.Get))
{
    <div class="form-inline">
        <label>Giá từ: </label>
        <input type="number" name="searchPrice"
               class="form-control"
               step="1000"
               value="@(ViewBag.SearchPrice ?? "")" />
        <input type="submit" value="Tìm kiếm" class="btn btn-primary" />
        @Html.ActionLink("Xem tất cả", "Index", null, new { @class = "btn btn-default", style = "margin-left:5px" })
        </div> }

